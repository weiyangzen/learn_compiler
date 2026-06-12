# Research: sources/linux/tools/testing/selftests/rcutorture/Makefile

## Purpose
Minimal selftest make entry for rcutorture that delegates almost all behavior to the scripts under `bin/` and shared selftest infrastructure.

## Important APIs/Data Structures
Important make variables/rules: shared kselftest make rules.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
rcutorture result directory conventions, qemu/KVM, shell tools.

## Integration Points
Integrated through the Linux kselftest directory structure.

## Risks
automation assumes stable result-directory layout and external tools such as qemu, make, awk, sed, ssh, or taskset.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
