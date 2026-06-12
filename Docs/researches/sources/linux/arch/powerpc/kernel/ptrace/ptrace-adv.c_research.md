# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-adv.c

## Purpose
`ptrace-adv.c` implements PowerPC ptrace stepping and hardware-breakpoint support for processors with advanced debug registers. It maps ptrace requests onto DBCR/IAC/DAC/DVC thread state.

## Important APIs/Data Structures
- Stepping helpers: `user_enable_single_step()`, `user_enable_block_step()`, `user_disable_single_step()`.
- Ptrace debug register compatibility: `ptrace_get_debugreg()`, `ptrace_set_debugreg()`.
- Extended debug ABI: `ppc_gethwdinfo()`, `ppc_set_hwdebug()`, `ppc_del_hwdebug()`.
- Internal slot managers: `set_instruction_bp()`, `del_instruction_bp()`, `set_dac()`, `del_dac()`, `set_dac_range()`.
- Central data is `task->thread.debug` with fields like `dbcr0`, `dbcr1`, `dbcr2`, `iac*`, `dac*`, and optional `dvc*`.

## Control Flow
- Single-step helpers update DBCR bits and `MSR_DE`, then toggle `TIF_SINGLESTEP`.
- `ppc_gethwdinfo()` reports capability counts and feature bits from compile-time constants and DAC-range support.
- `ptrace_set_debugreg()` implements the legacy single-watchpoint interface by programming `dac1` and DBCR mode bits.
- `ppc_set_hwdebug()` validates the user ABI structure, routes execute breakpoints to IAC handlers, exact data breakpoints to DAC handlers, and non-exact data ranges to `set_dac_range()` when supported.
- `ppc_del_hwdebug()` dispatches to instruction or data deletion by slot number and clears debug enable state when all active events are gone.

## Dependencies
- Requires `CONFIG_PPC_ADV_DEBUG_REGS` and architecture debug register definitions from `<asm/debug.h>`.
- Uses ptrace ABI types from shared headers, especially `struct ppc_hw_breakpoint` and `struct ppc_debug_info`.
- Relies on thread register state being live in `task->thread.regs`.

## Integration Points
- Serves as the debug backend chosen by the ptrace Makefile when advanced debug regs are enabled.
- `ptrace.c` calls its exported stepping and hardware-breakpoint functions for ABI requests such as `PPC_PTRACE_SETHWDEBUG` and `PTRACE_SET_DEBUGREG`.
- The ABI bridges both a legacy DABR-like interface and the richer PPC-specific breakpoint API.

## Risks
- Slot accounting is subtle: range breakpoints consume paired IAC/DAC resources, and mismanagement can return wrong slot numbers or leak active debug state.
- The file directly manipulates `MSR_DE` and DBCR bits; mistakes can leave tasks trapping unexpectedly or failing to trap.
- Validation is defensive but still architecture-specific; unsupported flag combinations must remain rejected to preserve ABI meaning.

## Test/Build Signals
- Capability counts are derived from compile-time constants like `CONFIG_PPC_ADV_DEBUG_IACS`, `...DACS`, and `...DVCS`.
- Correctness signals include successful compilation across DAC-range on/off configurations and runtime behavior of slot allocation/deallocation.
- There are no local self-tests; regression risk is concentrated in ptrace breakpoint setup/teardown paths.
