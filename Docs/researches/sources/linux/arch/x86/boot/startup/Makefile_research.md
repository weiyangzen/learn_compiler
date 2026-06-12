# Research: sources/linux/arch/x86/boot/startup/Makefile

## Purpose
Defines how the position-independent startup objects are built for early x86_64 boot and SEV startup. It strips out instrumentation, forces PIC/no-jump-table code generation, prefixes symbols with `__pi_`, and constrains object visibility so startup code cannot accidentally call arbitrary runtime code.

## Important APIs/Data Structures
- `KBUILD_CFLAGS` disables exports, stack protector, fortify, jump tables, ftrace, and LTO for this subtree.
- Sanitizer and coverage variables turn off KASAN, KCSAN, KMSAN, UBSAN, and KCOV instrumentation.
- `obj-$(CONFIG_X86_64)` and `obj-$(CONFIG_AMD_MEM_ENCRYPT)` choose the startup objects, while `lib-*` selects reusable helper objects like `la57toggle.o` and `efi-mixed.o`.
- The `%.pi.o` rule uses `objcopy --prefix-symbols=__pi_` to confine startup-callable symbols.

## Control Flow
Normal objects compile first under specially constrained flags. The makefile then derives `pi-objs`, runs objtool in `--noabs` mode to catch absolute relocations, prefixes symbols in the final `.pi.o` variants, and rewrites `obj-y` so those prefixed objects are what later links consume.

## Dependencies
Depends on the kernel build system, objtool, and the symbol exports in `exports.h` for the few startup routines that must remain reachable from non-startup code.

## Integration Points
This makefile is the build-time enforcement mechanism behind the startup subtree’s isolation model. Files like `map_kernel.c`, `gdt_idt.c`, `sme.c`, and `sev-startup.c` only become safe early-boot components because these flags and prefixing rules fence them in.

## Risks
If a required flag is dropped, the startup code may gain absolute relocations, instrumentation callbacks, or symbol visibility that break early boot in subtle ways. The prefixing rule also means any cross-tree caller must go through explicit `PROVIDE` aliases.

## Test/Build Signals
Build signal is strong: objtool and symbol-prefixing failures surface immediately. Runtime signal is early x86_64 startup code that remains relocation-safe and self-contained.
