# Research: sources/linux/arch/m68k/include/asm/kexec.h

## Purpose
Supplies the minimal m68k kexec architecture contract when `CONFIG_KEXEC_CORE` is enabled.

## Important APIs/Data Structures
- Defines `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, and `KEXEC_ARCH`.
- Provides a stub `crash_setup_regs()` inline for crash-kernel support.

## Control Flow
- All logic is compile-time gated on `CONFIG_KEXEC_CORE`; the only function currently performs no work.

## Dependencies
- Depends on generic kexec infrastructure for the surrounding definitions and on `struct pt_regs` from the wider architecture headers.

## Integration Points
- Included by generic kexec code when building the m68k architecture target.
- The no-op `crash_setup_regs()` indicates incomplete crash register capture integration compared with more mature architectures.

## Risks
- The stubbed crash-register setup means crash dump behavior may be incomplete or lose diagnostic state.
- Unlimited memory limit macros use `-1UL`, so any future hardware constraints would need explicit tightening elsewhere.

## Test/Build Signals
- Build signal is successful kexec compilation under `CONFIG_KEXEC_CORE`.
- Runtime validation would require actual kexec and crash-kernel execution; this header alone suggests only baseline enablement, not full crash-state fidelity.
