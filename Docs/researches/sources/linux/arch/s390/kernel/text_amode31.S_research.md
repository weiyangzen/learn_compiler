# Research: sources/linux/arch/s390/kernel/text_amode31.S

## Purpose
- Provides assembly helpers that must remain in a relocatable AMODE31 text section below 2 GiB, mainly for DIAG instructions and reset sequences that cannot rely on normal 64-bit text reachability.

## Important APIs and Data Structures
- `_diag14_amode31`, `_diag210_amode31`, `_diag8c_amode31`, `_diag26c_amode31`, `_diag0c_amode31`: low-level diagnostic wrappers with AMODE31 entry/exit handling.
- `_diag308_reset_amode31`: reset-and-continue path that saves control state, installs a restart PSW at absolute zero, issues DIAG 308, then restores ESAME state.
- `.amode31.data` symbols such as `restart_diag308_psw`, `ctlregs`, `fpctl`, and `prefix` store temporary machine state during reset.

## Control Flow
- Each wrapper switches to 31-bit addressing via `sam31`, issues the target DIAG, captures condition-code or fallback errno state, switches back with `sam64`, and returns through a local expoline-safe branch macro.
- Exception-table entries map DIAG faults to the local fault labels so callers get a controlled errno-like result instead of taking a fatal exception.
- `_diag308_reset_amode31` is the most complex path: save control registers/FPC/prefix/PSW bits, redirect absolute restart PSW, issue reset, force ESAME mode, and restore machine state before returning.

## Dependencies
- The `.amode31.text`/`.amode31.data` sections are placed and later relocated by `vmlinux.lds.S` and `setup.c`.
- Uses s390 DIAG and SIGP instruction semantics plus AMODE switching and exception-table support.

## Integration Points
- Consumed through higher-level DIAG operation tables in s390 kernel code, especially dump/reset and hypervisor-interaction paths.
- Relocation of the AMODE31 section in `setup.c` must update all references to these routines and data objects.

## Risks
- This code runs in extremely low-level contexts where wrong prefix, PSW, or control-register restoration can leave the machine unrecoverable.
- Because the section must stay reachable below 2 GiB, link/relocation handling is tightly coupled to the architecture linker script and boot relocation code.

## Test/Build Signals
- Build signals are successful inclusion in `.amode31.*` sections and correct symbol references from callers.
- Runtime confidence comes from working DIAG wrappers, successful dump/reset flows, and absence of AMODE31 relocation faults during boot.
