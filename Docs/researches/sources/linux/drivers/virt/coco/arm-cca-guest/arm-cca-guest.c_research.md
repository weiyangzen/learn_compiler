# Research: sources/linux/drivers/virt/coco/arm-cca-guest/arm-cca-guest.c

## Purpose
Registers an Arm CCA Realm attestation provider with the shared TSM report interface. It turns a userspace challenge blob into an RMM/RSI attestation token exposed as a TSM `outblob`.

## Important APIs/Data Structures
Main provider API is `arm_cca_report_new()` via `struct tsm_report_ops arm_cca_tsm_ops`. `struct arm_cca_token_info` tracks challenge pointer/size, bounce granule PA, current offset, and RSI result. It uses `rsi_attestation_token_init()`, `rsi_attestation_token_continue()`, `is_realm_world()`, and `tsm_report_register()`.

## Control Flow
Module init checks `is_realm_world()` and registers TSM ops. Report generation validates that `inblob` is 32 to 64 bytes, captures a CPU, runs RSI token init on that same CPU, allocates a max-size output buffer and one RSI granule bounce page, then loops calling token-continue on the same CPU until RSI reports success or failure. Retrieved chunks are copied from the bounce page into the output token.

## Dependencies
Depends on Arm64 Realm Services Interface helpers, SMP cross-call support, physical address translation, `linux/tsm.h`, and module platform-device ID autoload metadata for RSI availability.

## Integration Points
Userspace creates TSM configfs report items and writes challenge data. The shared TSM report core invokes this provider and owns freeing the resulting `report->outblob`. The module advertises a platform modalias matching `RSI_PDEV_NAME`.

## Risks
RSI init and continue must run on the same CPU; scheduling via `smp_call_function_single()` preserves that but can fail. The bounce page is manually freed and must be freed on every error path. If RMM reports a max size smaller than actual token data, a `WARN_ON()` catches potential overflow and truncates by breaking the loop.

## Test/Build Signals
Build requires Arm64 and TSM reports. Runtime tests should cover non-Realm init returning `-ENODEV`, challenge length validation, multi-continue token retrieval, RSI failure propagation, and configfs report generation through the shared TSM interface.
