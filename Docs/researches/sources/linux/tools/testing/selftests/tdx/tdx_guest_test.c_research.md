# Research: sources/linux/tools/testing/selftests/tdx/tdx_guest_test.c

## Purpose
Verifies that a TDX guest can request a TDREPORT from `/dev/tdx_guest` and that the returned report embeds caller-provided report data.

## Important APIs/Data Structures
Defines local structs mirroring TDX report layout: `tdreport_type`, `reportmac`, `td_info`, and `tdreport`; uses `struct tdx_report_req`, `TDX_REPORTDATA_LEN`, `TDX_CMD_GET_REPORT0`, and kselftest harness `TEST/ASSERT` macros.

## Control Flow
The `verify_report` test opens the TDX guest device, fills `req.reportdata` with deterministic bytes, issues the ioctl, optionally hex-dumps buffers when `DEBUG` is enabled, casts the report payload, compares embedded report data with the request, and closes the fd.

## Dependencies
Depends on `linux/tdx-guest.h`, `/dev/tdx_guest`, TDX-capable guest runtime, ioctl support, and `kselftest_harness.h`.

## Integration Points
Integrated by the TDX Makefile as `tdx_guest_test`; it validates the guest attestation ABI exposed by the kernel driver.

## Risks
Will fail on non-TDX guests or systems without the device node. Local struct layout must stay aligned with the UAPI/TDX module specification for the memcmp to remain meaningful.

## Test/Build Signals
Build uses static CFLAGS from the Makefile. Test signals are harness assertion pass/fail and process exit status.
