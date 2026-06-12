# Research: sources/linux/drivers/virt/coco/tdx-guest/tdx-guest.c

## Purpose
Implements Intel TDX guest userspace and TSM interfaces. It provides a miscdevice ioctl for TDREPORT generation, a TSM report provider for Quote generation, and sysfs measurement-register attributes for TDX RTMR/MR values.

## Important APIs/Data Structures
Key functions are `tdx_do_report()`, `tdx_do_extend()`, `tdx_mr_init()`, `tdx_report_new_locked()`, `tdx_guest_ioctl()`, `tdx_guest_init()`, and `tdx_guest_exit()`. Important structures include `struct tdx_report_req`, `struct tdx_quote_buf`, `struct tsm_measurements tdx_measurements`, `tdx_mrs[]`, and `struct tsm_report_ops tdx_tsm_ops`. Global buffers are `tdx_report_buf` and decrypted `quote_data`.

## Control Flow
Init checks CPU feature `X86_FEATURE_TDX_GUEST`, initializes measurement register backing by generating a TDREPORT, registers a miscdevice with a `measurements` group, allocates a decrypted quote buffer, and registers TSM report ops. The ioctl path handles `TDX_CMD_GET_REPORT0` by copying report data into a shared report buffer and issuing `tdx_mcall_get_report0()`. The TSM report path validates 64-byte report data, places a TDREPORT into the quote buffer, issues `tdx_hcall_get_quote()`, waits for VMM completion, validates status and length, and copies quote data to `outblob`.

## Dependencies
Depends on TDX assembly helpers (`tdx_mcall_get_report0()`, `tdx_mcall_extend_rtmr()`, `tdx_hcall_get_quote()`), CPU feature matching, miscdevice, set-memory encryption APIs, sockptr helpers, shared TSM report and measurement helpers, and SHA384 digest sizing.

## Integration Points
Userspace can use `/dev/tdx-guest` for raw TDREPORT generation and configfs TSM report items for quote generation. Sysfs measurement attributes are attached to the miscdevice through the generated TSM MR attribute group. TSM report visibility only exposes generation/provider and inblob/outblob for this provider.

## Risks
`mr_lock` serializes report and RTMR extend operations because they share `tdx_report_buf`. Quote buffer ownership is tracked by the VMM status field; in-flight timed-out requests block new ones with `-EBUSY`. `alloc_quote_buf()` returns `NULL` if `set_memory_decrypted()` fails but does not free the allocated pages in that failure path in this file. Freeing a quote buffer that cannot be re-encrypted intentionally leaks it.

## Test/Build Signals
Build with TDX guest driver, reports, and measurements enabled. Runtime tests should cover CPU feature gating, ioctl TDREPORT success/failure, MR refresh and extend sysfs behavior, quote timeout/status errors, out_len bounds, TSM configfs quote generation, and module exit re-encrypt/free paths.
