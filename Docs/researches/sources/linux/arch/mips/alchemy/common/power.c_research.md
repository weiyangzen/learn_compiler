# Research: sources/linux/arch/mips/alchemy/common/power.c

## Purpose
This file implements the Alchemy CPU sleep entry helper. Its main responsibility is to preserve a subset of core registers that are reset or become unreliable across sleep and restore them after the SoC-specific low-power routine returns.

## Important APIs/Data Structures
The file revolves around the saved-state arrays `sleep_sys_clocks`, `sleep_sys_pinfunc`, and `sleep_static_memctlr`.
The important routines are `save_core_regs()`, `restore_core_regs()`, and the public `au_sleep()`.

## Control Flow
`au_sleep()` is simple but critical. It snapshots system clock registers, pinmux state, and static-memory controller registers, then chooses one of `alchemy_sleep_au1000()`, `alchemy_sleep_au1550()`, or `alchemy_sleep_au1300()` based on CPU type. When control returns, it restores the saved register sets, taking care to write `CPUPLL` last and to skip that write entirely on parts where the PLL register is write-only.

## Dependencies
It depends on Alchemy register read/write helpers, CPU type detection, and the SoC-specific low-level sleep routines implemented elsewhere.

## Integration Points
This helper sits under broader Linux PM policy rather than registering itself directly. Drivers are expected to save their own device-local state, while this file handles only the shared core registers that board or peripheral drivers implicitly rely on after resume.

## Risks
Only a narrow hardware state subset is saved here. Any additional registers that matter for a particular sleep mode must be preserved elsewhere or resume will be incomplete. There is also no explicit error path from the low-level sleep helpers, so failures would surface only as bad post-resume state.

## Test/Build Signals
There is no initcall or log output in this file. The practical signal is suspend/resume correctness: clocks, pinmux, and static memory timing should survive an Alchemy sleep cycle without peripheral reinitialization failures.
