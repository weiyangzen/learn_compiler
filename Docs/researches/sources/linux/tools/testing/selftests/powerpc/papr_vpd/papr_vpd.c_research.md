# Research: sources/linux/tools/testing/selftests/powerpc/papr_vpd/papr_vpd.c

## Purpose
Tests the `/dev/papr-vpd` device ABI for opening, reading VPD handles, location-code behavior, and reread/close edge cases.

## Important APIs/Data Structures
Defines `DEVPATH` and tests `dev_papr_vpd_open_close()`, `dev_papr_vpd_get_handle_all()`, `dev_papr_vpd_get_handle_byte_at_a_time()`, `dev_papr_vpd_unterm_loc_code()`, `dev_papr_vpd_null_handle()`, `papr_vpd_close_handle_without_reading()`, `papr_vpd_reread()`, `get_system_loc_code()`, `papr_vpd_system_loc_code()`, and `main()`.

## Control Flow
The program opens the device, requests VPD handles through ioctl, reads data in full and byte-sized chunks, tests invalid location-code inputs, closes handles in different states, and validates system location-code behavior.

## Dependencies
Uses `asm/papr-vpd.h`, ioctl/open/read/close APIs, errno/string/stdlib, and `utils.h`.

## Integration Points
Built by the PAPR VPD Makefile and uses shared harness utilities for test sequencing and skip/fail reporting.

## Risks
VPD contents and location codes are platform-specific, so the test must validate ABI behavior without overfitting to one machine. Handle lifetime bugs can appear as fd leaks or inconsistent reread results.

## Test/Build Signals
Runtime pass means the device handles valid reads and defined error cases consistently with the PAPR VPD UAPI.
