# Research: sources/linux/arch/arm/kernel/atags.h

## Purpose
Declares the small ARM ATAGS interface used during early boot: conversion of deprecated parameter blocks and machine setup from ATAG lists.

## Important APIs/Data Structures
Exports `convert_to_tag_list(struct tag *tags)` and `setup_machine_tags(void *__atags_vaddr, unsigned int machine_nr)`. The interface revolves around `struct tag` and `struct machine_desc`.

## Control Flow
The header is mostly declarative. Under `CONFIG_ATAGS`, callers get the real `setup_machine_tags()` declaration. Without ATAGS support, an inline fallback prints an early error and spins forever.

## Dependencies
Assumes the surrounding translation units provide `struct tag`, `struct machine_desc`, `early_print()`, `true`, and `unreachable()`.

## Integration Points
Included by `atags_compat.c` and `atags_parse.c`. The non-ATAGS fallback makes early boot fail hard instead of proceeding with missing boot metadata.

## Risks
The fallback is intentionally non-recoverable. Any caller that reaches it on a non-ATAGS build cannot continue booting.

## Test/Build Signals
Behavior is configuration-driven. Build success depends on the included environment defining early-boot helpers and core tag types.
