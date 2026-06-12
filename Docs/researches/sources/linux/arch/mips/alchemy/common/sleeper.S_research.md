# Research: sources/linux/arch/mips/alchemy/common/sleeper.S

## Purpose
This assembly file implements the low-level suspend-to-RAM entry and wakeup-resume stubs for Alchemy SoCs. It is responsible for preserving CPU context, placing SDRAM into the correct self-refresh state for each memory-controller generation, and resuming execution after firmware returns from sleep.

## Important APIs/Data Structures
- Entry points: `alchemy_sleep_au1000`, `alchemy_sleep_au1550`, `alchemy_sleep_au1300`, and `alchemy_sleep_wakeup`.
- Macros `SETUP_SLEEP` and `DO_SLEEP` encapsulate register save/flush logic and the final SYS sleep register writes.
- The saved context is stored in a MIPS exception-frame style layout on the current stack (`PT_*` offsets from `<asm/stackframe.h>`).
- Wakeup handoff uses Alchemy scratch registers `sys_scratch0` and `sys_scratch1` to store SP and resume PC.

## Control Flow
Each sleep entry routine first runs `SETUP_SLEEP`: it saves GPRs and critical CP0 registers, flushes caches by calling `__flush_cache_all`, and programs firmware scratch registers to resume at `alchemy_sleep_wakeup`. It then preloads the tiny suspend sequence into cache so execution can continue after SDRAM is quiesced. The body of each variant issues different memory-controller commands: Au1000/Au1100/Au1500 use precharge, auto-refresh, and sleep; Au1550/Au1200 wait for self-refresh and then disable SDRAM clocks; Au1300 additionally disables ports, ODT, and isolation sequencing. After `DO_SLEEP` triggers system sleep, firmware eventually returns to `alchemy_sleep_wakeup`, which restores CP0 state, reapplies the Config[OD] fixup through `au1x00_fixup_config_od`, reloads GPRs, and returns to the caller.

## Dependencies
- MIPS assembly support headers for register names and stack frame offsets.
- External C helpers `__flush_cache_all` and `au1x00_fixup_config_od`.
- Fixed SoC register layouts for SYS and MEM control blocks.

## Integration Points
The C suspend path in Alchemy power-management code ultimately relies on these routines through `au_sleep()`. Correct behavior here is required before board-level suspend state restoration in files like `pm.c` can run.

## Risks
- The code is extremely hardware-specific and uses uncached physical addresses directly; any register definition mismatch can hang the system.
- Because SDRAM is being shut down, the small cached instruction window is mandatory; changes that increase code size without updating cache priming could break resume.
- Incomplete register save/restore would surface as post-resume corruption rather than clean failure.

## Test/Build Signals
- Build success depends on the MIPS assembler macros and exported helper symbols resolving correctly.
- Runtime validation is suspend/resume on each supported memory-controller family, especially checking return to userspace and preserved device state.
- Resume failures, hangs during self-refresh waits, or corrupted execution after wake are the key negative signals.
