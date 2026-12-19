# Digital Forensics Lab: Manual & Automated File Carving

**Analyst:** Wendell Twumasi  
**Environment:** Kali Linux (`kali-linux-2026.2-virtualbox-amd64`) in Oracle VirtualBox (`~/carvingLab`)  
**Source Artifact:** `usb_working.001` (derived from `usb_fat_carving.001` / `120M.7z`; 119.0 MB target)  
**Tools:** `Scalpel` (v1.60), `file`, `sha256sum`, `xxd`, `Binwalk`, `The Sleuth Kit` (`fls`)  
**Run Timestamp:** Saturday, December 19, 2026 (`06:32:26–06:32:30` UTC)

## Deliverables
- **Final Report (PDF):** [`report/Wendell_Twumasi_File_Carving_Lab_Report.pdf`](report/Wendell_Twumasi_File_Carving_Lab_Report.pdf)
- **Scalpel Audit Log (#18):** [`evidence/audit.txt`](evidence/audit.txt) (`1,570` bytes, 17 carved JPEGs, `Chop = NO`)
- **Post-Carve Verification Log:** [`evidence/appendix_verification.txt`](evidence/appendix_verification.txt) (`file` magic-byte checks + SHA-256 digests)
- **Active Config Snapshot:** [`evidence/scalpel_jpg_rules.txt`](evidence/scalpel_jpg_rules.txt) (lines 87–88 Exif & JFIF `REVERSE` rules)

## Key Findings
- **Configuration:** Enabled Exif (`\xff\xd8\xff\x3f\x3f\x3f\x45\x78\x69\x66`) and JFIF (`\xff\xd8\xff\x3f\x3f\x3f\x4a\x46\x49\x46`) JPEG rules with `\xff\xd9` footers in `/etc/scalpel/scalpel.conf`; kept `gif` and section headers commented out.
- **Carving Output:** Completed in 4 seconds, recovering **17 JPEGs** (8 in `jpg-0-0`, 9 in `jpg-1-0`) with zero chopped files.
- **Integrity Verification:** `17/17` files verified as valid `JPEG image data` via `file`. Matching-dimension pairs (`00000008.jpg`/`00000009.jpg` at `360x540`, `00000013.jpg`/`00000014.jpg` at `256x144`, `00000015.jpg`/`00000016.jpg` at `750x1334`) have distinct SHA-256 hashes.
- **Working Image SHA-256 (`usb_working.001`):** `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9`

## Evidence Index (#1–#19)
| Item | Artifact | Notes |
| --- | --- | --- |
| #1–#11 | Prior manual carving & partition checks | Archived outside this repo |
| #12 | File system / offset verification | Archived outside this repo |
| #13–#14 | `fls` / filesystem checks | Archived outside this repo |
| #15 | `screenshots/15_scalpel_configuration.png` | Active JPEG rules in `scalpel.conf` |
| #16 | `screenshots/16_scalpel_carving_execution.png` | 100% passes, 17 files carved, 4s |
| #17 | `screenshots/17_scalpel_output_directory.png` | `audit.txt`, `jpg-0-0`, `jpg-1-0` |
| #18 | `evidence/audit.txt` | 1,570-byte Scalpel audit log |
| #19 | `screenshots/19_recovered_jpegs_preview.png` | Preview of carved JPEGs (`00000000.jpg` & `00000009.jpg`) |

