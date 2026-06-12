# Research: sources/llvm-project/flang-rt/lib/runtime/extensions.cpp

## Purpose
Provides nonstandard and compatibility runtime entry points historically expected by Fortran programs, including memory allocation, command-line helpers, file-position helpers, timing, random number routines, signals, user/host queries, and miscellaneous extensions.

## Important APIs/Data Structures
Exports procedures such as `flush`, `Flush`, `fdate`, `Malloc`, `Free`, `iargc`, `getarg`, `getlog`, `Signal`, `Sleep`, `access`, `Chdir`, `hostnm`, `ierrno`, `qsort`, `Perror`, `time`, `mclock`, `Irand`, `srand`, `ShowDescriptor`, `Fseek`, `Ftell`, and `fnum`. Static locks protect random seed and selected time state.

## Control Flow
Most entry points adapt Fortran calling conventions to C/POSIX/Windows functions, copying and padding fixed-length character results. File routines map unit numbers through the I/O unit layer. Random routines update a shared seed under lock. Time routines use environment-configured behavior where applicable.

## Dependencies
Depends on extension headers, unit management, descriptors, environment, locks, tools, command runtime APIs, I/O APIs, libc, signal, chrono/thread, and platform-specific Windows/POSIX headers.

## Integration Points
These symbols bridge legacy source expectations to the modern Flang runtime. They integrate with external unit state for flush/seek/tell and with command-line/environment runtime support for argument and login functions.

## Risks
The file mixes many platform-specific compatibility contracts. Thread safety is selective. Legacy ABI naming macros must remain stable, and behavior may intentionally differ from standard intrinsics.

## Test/Build Signals
Tests should exercise extension symbols on each supported OS, especially character padding, errno propagation, file unit mapping, random determinism, and signal/timing behavior. Build coverage should include Windows and POSIX branches.
