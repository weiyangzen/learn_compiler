# Research: sources/linux/arch/parisc/kernel/alternative.c

## Purpose
Implements PA-RISC runtime alternative patching so the kernel can replace instructions based on CPU, cache, TLB, and platform capabilities.

## Important APIs/Data Structures
Key callable interfaces are `setup_no_alternatives`, `apply_alternatives`, `apply_alternatives_all`.

## Control Flow
Boot or module code enters through `apply_alternatives()`, computes a bitmask of machine capabilities, walks each `alt_instr` entry, and either skips or patches the original site in place. `apply_alternatives_all()` wraps that pass with temporary writable text permissions and then disables static branches for absent caches when the cache descriptors show empty I-cache or D-cache hardware.

## Dependencies
Direct dependencies visible in the file include `asm/processor.h`, `asm/sections.h`, `asm/alternative.h`, `asm/cacheflush.h`, `linux/module.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
It integrates directly with `asm/alternative.h` metadata, `cache_info` and CPU capability state from cache/processor discovery, static keys representing cache presence, and text-permission helpers that temporarily make kernel text writable.

## Risks
It rewrites live kernel text based on capability bits. Wrong condition masks, instruction-length interpretation, or replacement encodings would corrupt executable code very early in boot or while loading modules.

## Test/Build Signals
Boot logs from the `alternatives:` info messages are the main runtime signal, and build coverage comes from linking with alternative metadata and cache static keys. A missing or obviously wrong patch count is the first sign of breakage.
