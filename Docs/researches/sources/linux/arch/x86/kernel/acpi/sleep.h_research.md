# Research: sources/linux/arch/x86/kernel/acpi/sleep.h

## Purpose
This header defines the narrow interface shared by x86 ACPI sleep C code and the wake/suspend assembly stubs.

## Important APIs/Data Structures
- External state declarations: `saved_video_mode`, `saved_magic`, and `wake_sleep_flags`.
- External entry points: `wakeup_pmode_return`, `wakeup_long64()`, `do_suspend_lowlevel()`, and `x86_acpi_suspend_lowlevel()`.
- The assembly-callable prototype `asmlinkage acpi_status x86_acpi_enter_sleep_state(u8 state)` is declared here.

## Control Flow
- There is no executable logic in this header; its control-flow role is to guarantee that `sleep.c`, `boot.c`, and the 32/64-bit wakeup assembly agree on symbol names and calling conventions.

## Dependencies
- Includes `<linux/linkage.h>` for `asmlinkage`.
- Depends on ACPI types being visible at the includer site for `acpi_status` and `u8`.

## Integration Points
- `boot.c` includes this header to initialize the low-level suspend callback pointer.
- `sleep.c` and the assembly files include or rely on the declarations to share resume state and entry points.

## Risks
- Any symbol or type mismatch here breaks the C/assembly boundary in ways the compiler may not catch cleanly.
- The header intentionally exposes raw globals used across architecture-specific resume code, so ABI drift is high risk.

## Test/Build Signals
- This file is purely a compile-time contract.
- Successful linkage of the sleep and wakeup objects is the primary signal that the interface still matches.
