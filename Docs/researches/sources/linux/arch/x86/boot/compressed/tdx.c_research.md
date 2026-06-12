# Research: sources/linux/arch/x86/boot/compressed/tdx.c

## Purpose
Detects whether the compressed boot stub is running as an Intel TDX guest and, if so, swaps port-I/O operations over to TDVMCALL-based hypercalls. That keeps existing early console and setup code working in an environment where raw I/O instructions are not appropriate.

## Important APIs/Data Structures
- `__tdx_hypercall_failed` converts unrecoverable TD call failures into a compressed-boot fatal error.
- `tdx_io_in` and `tdx_io_out` marshal I/O exits through `struct tdx_module_args` and `__tdx_hypercall`.
- Wrappers `tdx_inb`, `tdx_outb`, and `tdx_outw` match the `port_io_ops` function-pointer shape.
- `early_tdx_detect` checks the TDX CPUID signature and rewires `pio_ops` when the guest is TDX.

## Control Flow
The early boot path calls `early_tdx_detect` before console setup. It queries `TDX_CPUID_LEAF_ID`, compares the returned vendor signature against `TDX_IDENT`, and returns silently on non-TDX systems. On a TDX guest it replaces `pio_ops.f_inb`, `f_outb`, and `f_outw` with wrappers that translate each port-I/O request into a standardized TDVMCALL exit.

## Dependencies
Depends on `cpuflags.c` for CPUID access, `io.h` for the `pio_ops` dispatch table, `asm/shared/tdx.h` for hypercall ABI definitions, and the shared assembly/C TDX helpers brought in through `tdcall.S` and `tdx-shared.c`.

## Integration Points
This file is the reason early boot code can keep using `inb`/`outb`/`outw` after `init_default_io_ops()`: the TDX path overrides those callbacks centrally instead of touching every caller. `misc.c` explicitly invokes it before `console_init()`.

## Risks
Only byte and word output plus byte input are overridden here, so callers that assume broader port-I/O coverage would still need more hooks. Hypercall failure in the read path degrades to `UINT_MAX`, while unrecoverable shared-helper failures terminate boot outright.

## Test/Build Signals
Build signal is successful linkage with the shared TDX support code when `CONFIG_INTEL_TDX_GUEST` is enabled. Runtime signal is that early serial and other port-I/O users keep functioning under TDX rather than faulting on raw I/O.
