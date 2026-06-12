# Research: sources/linux/tools/include/nolibc/elf.h

## Purpose

`elf.h` is a nolibc shim that exposes Linux ELF UAPI definitions to programs expecting an ELF header.

## Important APIs and Data Structures

The API surface is inherited from `<linux/elf.h>`, including ELF header structures, program header structures, auxiliary-vector constants, and machine/type definitions.

## Control Flow

There is no runtime flow. Including this header forwards the relevant Linux ELF definitions under a nolibc include guard.

## Dependencies

The header includes `nolibc.h` and `<linux/elf.h>`.

## Integration Points

It is included by `nolibc.h`, and it complements `crt.h` and `sys/auxv.h` for programs that inspect ELF or auxiliary-vector state.

## Risks

The shim follows Linux UAPI rather than a full libc `<elf.h>`, so non-Linux extensions or libc-specific aliases may be absent.

## Test and Build Signals

Signals include compiling code that references `Elf32_*`, `Elf64_*`, `AT_*`, and `EM_*` names through nolibc, plus builds against current Linux UAPI headers.
