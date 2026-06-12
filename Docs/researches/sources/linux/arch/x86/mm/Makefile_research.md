# Research: sources/linux/arch/x86/mm/Makefile

## Purpose
Defines how the x86 memory-management subdirectory is built, including object selection by configuration option and selective disabling of sanitizers/instrumentation for fragile low-level objects.

## Important APIs/Data Structures
- Kbuild variables such as `obj-y`, `obj-$(CONFIG_...)`, `KCOV_INSTRUMENT_*`, `KASAN_SANITIZE_*`, `KCSAN_SANITIZE`, `KMSAN_SANITIZE_*`, and `CFLAGS_*`.
- Key object lists include always-built files like `extable.o` and `cpu_entry_area.o`, optional files like `dump_pagetables.o`, `debug_pagetables.o`, and `amdtopology.o`, and subdirectory inclusion via `pat/`.

## Control Flow
- Establishes unconditional instrumentation exclusions for objects that cannot safely tolerate KCOV/KASAN/KMSAN/KCSAN wrapping.
- Adds baseline MM objects to `obj-y`, then conditionally appends feature-specific objects based on config symbols like `CONFIG_AMD_NUMA`, `CONFIG_PTDUMP`, and `CONFIG_X86_MEM_ENCRYPT`.
- Applies special compiler flags for selected files such as `physaddr.o`.

## Dependencies
- Depends on the kernel Kbuild system and on the relevant `CONFIG_*` symbols from the x86 kernel configuration.

## Integration Points
- Governs whether the listed C sources in this work item are compiled at all and under what instrumentation regime.
- Particularly important for `cpu_entry_area.o`, `dump_pagetables.o`, `debug_pagetables.o`, `amdtopology.o`, and `extable.o`.

## Risks
- Misconfigured sanitizer flags here can make early boot or page-table code recurse or fail before normal diagnostics are available.
- Because this Makefile controls low-level MM objects, build changes can have architecture-wide boot consequences.

## Test/Build Signals
- Primary signal is successful Kbuild integration under the relevant `CONFIG_*` combinations.
- Optional object inclusion is observable from `.o` presence and link results for configs like `CONFIG_PTDUMP_DEBUGFS` and `CONFIG_AMD_NUMA`.
