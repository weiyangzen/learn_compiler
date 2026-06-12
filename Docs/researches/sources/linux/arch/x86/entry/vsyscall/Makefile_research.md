# Research: sources/linux/arch/x86/entry/vsyscall/Makefile

## Purpose
Conditionally builds the legacy x86-64 vsyscall emulation support.

## Important APIs/Data Structures
The only declaration is `obj-$(CONFIG_X86_VSYSCALL_EMULATION) += vsyscall_64.o vsyscall_emu_64.o`. That selects the emulation logic and the physical vsyscall page image together.

## Control Flow
Kbuild either includes or excludes the two objects based on `CONFIG_X86_VSYSCALL_EMULATION`. There are no custom rules.

## Dependencies
Depends on Kconfig enabling of legacy vsyscall emulation. The chosen objects implement both runtime emulation policy and the executable page contents.

## Integration Points
This file is the build gate for the old fixed-address vsyscall ABI. If disabled, the runtime mapping and fault-emulation logic do not get built.

## Risks
The risk here is mainly configuration mismatch: building one half without the other would be invalid, which is why both objects are selected together.

## Test/Build Signals
Signals are whether the objects appear in the build under the expected config and whether x86-64 kernels expose or emulate the vsyscall page according to boot policy.
