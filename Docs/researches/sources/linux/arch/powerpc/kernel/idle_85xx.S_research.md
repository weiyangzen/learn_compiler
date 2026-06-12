# Research: sources/linux/arch/powerpc/kernel/idle_85xx.S

## Purpose
This file implements 32-bit e500/85xx idle entry and wakeup restoration, handling the difference between classic e500 HID0-based low-power states and e500mc wait-based idle.

## Important APIs/data structures
- Main idle entry: `e500_idle`.
- Wakeup helper: `power_save_ppc32_restore`.
- Thread flag coordination via `_TLF_NAPPING`.
- CPU feature gates for DOZE/NAP and `CONFIG_PPC_E500MC`.

## Control flow
- `e500_idle` marks the current thread as napping so exception return logic knows to resume the caller.
- On e500mc, it simply enables external interrupts and loops on `wait`, relying on any real interrupt to unwind back through LR.
- On older e500 parts, it chooses DOZE or NAP based on feature bits and runtime `powersave_nap`, optionally flushes L1 dcache before NAP, programs HID0, enables `MSR_WE|MSR_EE`, and spins until wakeup.
- `power_save_ppc32_restore` patches the interrupted frame so return resumes through LR instead of re-entering the idle loop.

## Dependencies
- Register and thread-offset headers plus feature-fixup macros.
- Runtime variable `powersave_nap`.
- External helper `flush_dcache_L1`.

## Integration points
- Acts as a low-level platform idle body called from higher-level idle code.
- Relies on the generic interrupt/exception return machinery to honor `_TLF_NAPPING`.

## Risks
- Behavior is split sharply by `CONFIG_PPC_E500MC`; regressions may only appear on one family.
- The non-mc path changes HID0 and MSR state directly, so ordering mistakes can hang the core.
- Wakeup depends on the saved-frame rewrite remaining compatible with trap-frame layout.

## Test/build signals
- Main build gate is `CONFIG_PPC_E500MC`, with feature fixups further specializing runtime behavior.
- Runtime signal is stable idle entry/exit on 85xx/e500 systems and correct interrupt wake behavior.
- No self-tests are present.
