# Research: sources/linux/tools/accounting/Makefile

## Purpose
This Makefile builds and cleans the Linux task/accounting sample tools in `tools/accounting`.

## Important APIs/Data Structures
`PROGS` lists `getdelays`, `procacct`, and `delaytop`. `CFLAGS` appends `-Wall -Wextra`. `all` builds every program; `clean` removes binaries.

## Control Flow
The default target compiles each listed C file into an executable using implicit make rules and the configured C compiler. `clean` deletes the executables.

## Dependencies
The programs depend on host libc and kernel UAPI headers for generic netlink, taskstats, cgroupstats, and process accounting.

## Integration Points
These tools are standalone userspace companions for kernel taskstats/accounting facilities. They are usually built directly with `make -C tools/accounting`.

## Risks
Implicit build rules rely on source filenames matching program names. Host kernel headers must be compatible with the expected UAPI structures.

## Test/Build Signals
`make -C sources/linux/tools/accounting` should produce `getdelays`, `procacct`, and `delaytop`; `make clean` should remove those binaries.
