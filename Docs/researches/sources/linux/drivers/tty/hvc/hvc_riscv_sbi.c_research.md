# Research: sources/linux/drivers/tty/hvc/hvc_riscv_sbi.c

## Purpose
This file implements an HVC backend for RISC-V SBI console mechanisms. It supports the newer SBI debug console extension when available and falls back to SBI v0.1 console calls when configured.

## Important APIs/data structures
Two `hv_ops` tables are defined: `hvc_sbi_dbcn_ops` for `sbi_debug_console_read/write`, and `hvc_sbi_v01_ops` for byte-at-a-time `sbi_console_getchar/putchar`. `hvc_sbi_init()` chooses which operations to register.

## Control flow
At `device_initcall`, the driver checks `sbi_debug_console_available`. If true, it allocates HVC device 0 with debug-console ops and instantiates console index 0. Otherwise, if `CONFIG_RISCV_SBI_V01` is enabled, it does the same using legacy v0.1 operations. If neither path is available, initialization returns `-ENODEV`.

## Dependencies
The file depends on RISC-V `asm/sbi.h`, Linux init/error helpers, and the common HVC core.

## Integration points
It integrates with the HVC core as a polling backend without notifier callbacks. The selected `hv_ops` instance is passed to both `hvc_alloc()` and `hvc_instantiate()` so the tty and console paths match.

## Risks
The legacy v0.1 path writes and reads one byte per SBI call, so performance is limited. There are no IRQ notifiers, so input responsiveness depends on the generic HVC polling loop. The debug console path depends on firmware advertising the extension accurately.

## Test/build signals
Build signals are RISC-V SBI definitions and selected config paths. Runtime signals include `/dev/hvc0` allocation, console index 0 instantiation, visible output through SBI, and graceful `-ENODEV` when no supported SBI console exists.
