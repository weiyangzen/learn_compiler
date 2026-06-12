# Research: sources/linux/net/ethernet/Makefile

## Purpose
This Makefile controls objects built for the Linux Ethernet layer directory represented in this subset. It unconditionally includes the core Ethernet object.

## Important APIs/Data Structures
- `obj-y += eth.o` adds `eth.o` to the built-in object list for this directory.
- The file uses standard kernel kbuild syntax and contains no C data structures.

## Control Flow
- Build control is declarative: when the parent kbuild descends into this directory, `eth.o` is selected for built-in linkage.

## Dependencies
- Depends on kernel kbuild variables and the presence of `eth.c` in the same directory.
- No conditional config symbols appear in this file.

## Integration Points
- Integrates the Ethernet layer object into the broader networking build through the parent Makefile hierarchy.
- The DSA files in this work item ultimately depend on Ethernet core types and behavior built elsewhere, but this Makefile only names `eth.o`.

## Risks
- Because `eth.o` is unconditional, missing or broken `eth.c` would fail the directory build.
- Additional Ethernet objects would need explicit kbuild entries; none are declared here.

## Test/Build Signals
- Build signal is kbuild compiling and linking `eth.o` when this directory is visited.
- A minimal validation is that `make` sees this Makefile and includes exactly one object from it.
