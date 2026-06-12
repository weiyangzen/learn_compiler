# Research: sources/linux/arch/mips/include/asm/mips-r2-to-r6-emul.h

## Purpose
This header defines interfaces and instrumentation for the MIPS Release 2 to Release 6 emulation layer. It describes per-CPU/debugfs statistics, decoder table entries, and configuration-dependent decoder stubs.

## Important APIs/data structures
- `struct mips_r2_emulator_stats` and `struct mips_r2br_emulator_stats`: counters for emulated instruction families.
- `MIPS_R2_STATS(M)` and `MIPS_R2BR_STATS(M)`: conditional debugfs-aware accounting macros.
- `struct r2_decoder_table`: instruction mask/match plus decode function pointer.
- `do_trap_or_bp()`: exported trap helper.
- `mipsr2_emulation`, `mipsr2_decoder()`, and `NO_R6EMU`.

## Control flow
1. Trap/emulation code decodes a faulting instruction and may call `mipsr2_decoder()`.
2. When debugfs support is enabled, the stats macros disable preemption, increment per-CPU counters, optionally inspect the next instruction, then re-enable preemption.
3. When the emulator is disabled in Kconfig, the inline decoder stub returns `0` and `mipsr2_emulation` is a local static.

## Dependencies
- Depends on `struct pt_regs`, per-CPU infrastructure, user-access helpers like `__get_user`, preemption control, and breakpoint helpers such as `BREAK_MATH(0)`.
- Several external per-CPU stats objects are implied by the macros.

## Integration points
- Exception handling and illegal-instruction emulation for r6 CPUs needing legacy instruction support.
- Debugfs statistics reporting for emulator activity.

## Risks
- The macros read from `regs->cp0_epc`, so faulting or unmapped user addresses can complicate accounting paths.
- Preemption disable/enable in statistics paths adds overhead in hot exception paths.
- `NO_R6EMU` silently disables emulation based on runtime state, so behavior depends on both CPU revision and the toggle variable.

## Test/build signals
- Build signal is correct stubbing with and without `CONFIG_MIPSR2_TO_R6_EMULATOR` and `CONFIG_DEBUG_FS`.
- Runtime signals include successful emulation of unsupported legacy instructions and incrementing debugfs counters where enabled.
