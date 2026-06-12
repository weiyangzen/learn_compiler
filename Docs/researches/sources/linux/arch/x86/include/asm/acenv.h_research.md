# Research: sources/linux/arch/x86/include/asm/acenv.h

## Purpose
This header provides x86-specific ACPICA environment hooks, especially cache-flush behavior, global-lock helpers, and a few low-level math macros used by ACPI code.

## Important APIs/Data Structures
- `ACPI_FLUSH_CPU_CACHE()` performs `wbinvd()` unless the kernel is running under a hypervisor.
- `ACPI_ACQUIRE_GLOBAL_LOCK` and `ACPI_RELEASE_GLOBAL_LOCK` wrap the x86 ACPI global-lock helpers.
- `ACPI_DIV_64_BY_32` and `ACPI_SHIFT_RIGHT_64` are inline-assembly arithmetic helpers.

## Control Flow
- ACPI code includes this header to get architecture-specialized implementations of ACPICA environment hooks.
- Cache flushing is bypassed inside VMs because guest sleep-state changes do not imply host cache-coherency risks.

## Dependencies
- Depends on x86 special instruction helpers from `<asm/special_insns.h>`.
- Expects the lock functions to be implemented elsewhere in x86 ACPI support code.

## Integration Points
- Sits at the boundary between ACPICA and x86-specific low-level operations.

## Risks
- The hypervisor shortcut in `ACPI_FLUSH_CPU_CACHE()` is policy-sensitive; changing it affects suspend/resume semantics in guests.
- The arithmetic helpers are inline assembly and assume x86 register conventions exactly.

## Test/Build Signals
- ACPI suspend/resume behavior and global-lock correctness are the main runtime signals.
- Build success confirms ACPICA’s expected macro interface is still satisfied on x86.
