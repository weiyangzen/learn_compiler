# Research: sources/linux/security/Kconfig.hardening

## Purpose

`security/Kconfig.hardening` defines kernel hardening configuration options for automatic memory initialization, stack erasure, heap zeroing, register clearing, fortified string/memory operations, hardened usercopy, linked-list checking, Rust bitmap checks, data-corruption BUG behavior, and randomized structure layout.

## Important APIs and Data Structures

- Compiler capability probes include `CC_HAS_AUTO_VAR_INIT_PATTERN`, `CC_HAS_AUTO_VAR_INIT_ZERO_*`, `CC_HAS_SANCOV_STACK_DEPTH_CALLBACK`, `CC_HAS_ZERO_CALL_USED_REGS`, and `CC_HAS_RANDSTRUCT`.
- Stack options include `INIT_STACK_*`, `KSTACK_ERASE`, `GCC_PLUGIN_STACKLEAK`, `KSTACK_ERASE_TRACK_MIN_SIZE`, `KSTACK_ERASE_METRICS`, and `KSTACK_ERASE_RUNTIME_DISABLE`.
- Heap/register options include `INIT_ON_ALLOC_DEFAULT_ON`, `INIT_ON_FREE_DEFAULT_ON`, and `ZERO_CALL_USED_REGS`.
- Bounds/data-structure options include `FORTIFY_SOURCE`, `HARDENED_USERCOPY`, `LIST_HARDENED`, `RUST_BITMAP_HARDENED`, and `BUG_ON_DATA_CORRUPTION`.
- Randstruct options include `RANDSTRUCT_NONE`, `RANDSTRUCT_FULL`, `RANDSTRUCT_PERFORMANCE`, `RANDSTRUCT`, and `GCC_PLUGIN_RANDSTRUCT`.

## Control Flow

Kconfig presents grouped menus. Compiler probes first establish which mitigation choices are possible. Choice blocks select one stack initialization mode and one randstruct mode. Other symbols are standalone booleans with dependency gates, defaults, implications, or selects. The hardening menu is sourced from `security/Kconfig`.

## Dependencies

Dependencies include compiler option support, `KMSAN`, `HAVE_ARCH_KSTACK_ERASE`, `GCC_PLUGINS`, `PROC_FS`, `ARCH_HAS_FORTIFY_SOURCE`, `HARDENED_USERCOPY`, `RUST`, `MODULES`, `MODVERSIONS`, `COMPILE_TEST`, architecture/compiler versions, and sanitizer support.

## Integration Points

The symbols set here feed compiler flags, GCC plugins, allocator behavior, syscall stack erasure, `/proc` metrics, usercopy checks, list integrity checks, Rust API assertions, and module versioning for randstruct. They are cross-cutting build and runtime hardening controls.

## Risks

Many options trade security coverage for compatibility, performance, memory use, or image size. Pattern stack initialization can expose latent uninitialized-variable bugs. Init-on-free is more costly than init-on-alloc. Randstruct complicates forensic tooling and external module compatibility unless seed handling is controlled. Compiler-version gates are important because enabling buggy compiler features can break builds or generate unsafe code.

## Test and Build Signals

Signals include correct compiler feature detection, successful allmodconfig/defconfig builds across GCC and Clang, expected compiler flags in verbose builds, KUnit or runtime tests for usercopy/list/bitmap checks, measurable sysctl/proc behavior for stack erasure, and boot/runtime validation under selected hardening combinations.
