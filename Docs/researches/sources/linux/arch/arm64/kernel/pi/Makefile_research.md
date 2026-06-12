# Research: sources/linux/arch/arm64/kernel/pi/Makefile

## Purpose
Defines how the position-independent arm64 startup objects in `arch/arm64/kernel/pi/` are compiled and transformed into `__pi_`-prefixed objects used before normal kernel relocation and full runtime are available.

## Important APIs/Data Structures
Its main “interfaces” are build rules: `%.pi.o` objcopy transformation, the `relacheck` host tool, special CFLAGS for PI code, and the `obj-y` list that decides which PI objects are linked.

## Control Flow
The Makefile strips ftrace, SCS, LTO, stack protector, unwind tables, and other normal kernel instrumentation; forces PIE/freestanding compilation; and uses objcopy to prefix symbols and remove GNU property notes. `map_range.o` gets strict alignment because PI code may run with the MMU off. Conditional object lists add relocation, early KASLR, and SCS patching support only when the matching configs are enabled.

## Dependencies
Depends on Kbuild variables from the wider kernel build system, the local `relacheck` host program, libfdt include paths, and generic objcopy rules.

## Integration Points
This Makefile is the build-time root for the PI startup library that `head.S` jumps into via `__pi_early_map_kernel` and related symbols. Its output objects are later exported through linker aliases in `image-vars.h`.

## Risks
PI code has unusually strict constraints; enabling the wrong compiler instrumentation would break early boot in ways that are difficult to diagnose. The objcopy prefixing and section rewriting must stay synchronized with the linker/export logic.

## Test/Build Signals
Build signals are explicit compiler-flag filtering, the `relacheck` enforcement step, and conditional `obj-y` membership tied to relocatable/KASLR/SCS configs.
