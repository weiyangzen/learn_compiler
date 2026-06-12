# Research: sources/linux/arch/mips/kernel/mips-r2-to-r6-emul.c

## Purpose
This file emulates selected MIPS Release 2 instructions for Release 6 CPUs running older userspace binaries. It decodes trapped user instructions, emulates arithmetic, branch-likely, HI/LO, LL/SC, DSP/FPU-adjacent cases, handles delay-slot corner cases, and optionally exports per-CPU debugfs statistics.

## Important APIs/Data Structures
- `mipsr2_decoder()` is the central decode-and-emulate entry point.
- `mipsr6_emul()` provides a fast path for some delay-slot instructions to avoid the slower trampoline-based delay-slot emulator.
- Decoder tables such as `spec_op_table` and `spec2_op_table` map instruction patterns to handlers like `movf_func()`, `jr_func()`, `mult_func()`, and many others.
- Per-CPU stats structures `mipsr2emustats`, `mipsr2bdemustats`, and `mipsr2bremustats` back the debugfs reports.

## Control Flow
- Boot can enable the feature through `__setup("mipsr2emu", ...)`, setting `mipsr2_emulation`.
- On a trapped unsupported instruction, external trap code calls `mipsr2_decoder()`, which computes return EPC, decodes the opcode group, runs the appropriate emulation helper, and may loop for multi-pass cases.
- `jr_func()` is a representative complex path: it forbids delay-slot nesting, computes the jump target EPC, fetches the delay-slot instruction from userspace, tries the fast-path emulator, and falls back to the slower delay-slot trampoline emulation when needed.
- Under `CONFIG_DEBUG_FS`, `mipsr2_emul_show()` and `mipsr2_clear_show()` expose and optionally reset per-CPU counters via files created at `device_initcall` time.

## Dependencies
- Uses instruction decoding helpers from `<asm/inst.h>`, branch logic from `<asm/branch.h>`, FPU emulation hooks, and userspace memory access helpers.
- Depends on global `mips_debugfs_dir` for the optional statistics files.

## Integration Points
- Sits in the MIPS reserved-instruction / emulation path and directly affects old userspace compatibility on R6 kernels.
- Exposes observability through debugfs for emulator hit rates and branch-delay cases.

## Risks
- This file is ABI-critical and very large; a wrong emulation result silently breaks userspace semantics.
- Delay-slot, FPU, and LL/SC cases are particularly subtle because they combine architectural side effects with exception recovery.
- Bugs may only appear on specific instruction encodings or 32-bit versus 64-bit kernels.

## Test/Build Signals
- Runtime validation requires executing representative R2 binaries on R6 hardware and checking both successful execution and debugfs counters.
- `CONFIG_DEBUG_FS` adds the `r2_emul_stats` and `r2_emul_stats_clear` files as observability signals.
