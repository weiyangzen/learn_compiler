# Research: sources/linux/arch/powerpc/kernel/cputable.c

## Purpose
Owns runtime CPU identification and activation of the global `cur_cpu_spec`, bridging compile-time CPU tables with the actual processor PVR and initializing jump-label feature keys.

## Important APIs/data structures
- Global state: `the_cpu_spec`, exported `cur_cpu_spec`, and `powerpc_base_platform`.
- `set_cur_cpu_spec()`: copies a supplied `struct cpu_spec` into the live global instance.
- `setup_cpu_spec()`: copies a matched table entry, preserves PMU info across logical-PVR overrides, enables 32-bit KUAP by default, sets the base platform string, and invokes `cpu_setup`.
- `identify_cpu()` and `identify_cpu_name()`: PVR-table lookup helpers.
- `cpu_feature_keys_init()` and `mmu_feature_keys_init()`: disable static branches for unsupported features.

## Control flow
- `identify_cpu()` scans `cpu_specs[]` from the included table header and hands the matched entry to `setup_cpu_spec()`.
- `setup_cpu_spec()` copies the entry into `the_cpu_spec`, performs fixups, publishes `cur_cpu_spec`, and conditionally runs the setup hook on ppc64/BookE.
- Later boot code can call the jump-label initializers to specialize runtime feature checks.

## Dependencies
- Includes `cpu_specs.h` for the selected `cpu_specs[]` table.
- Depends on `<asm/cputable.h>`, `<asm/mmu.h>`, `<asm/cpu_setup.h>`, and jump-label support from `<linux/jump_label.h>`.

## Integration points
- Called by `early_init()` in `early_32.c` and other early boot paths.
- Feeds nearly every CPU feature decision through the exported `cur_cpu_spec`.
- Supports device-tree feature mode indirectly because `dt_cpu_ftrs.c` uses `set_cur_cpu_spec()` and the same global state.

## Risks
- Wrong table ordering or copy/fixup logic will corrupt global CPU feature state early in boot.
- The logical-PVR PMU preservation path is subtle; removing it would break compatibility-mode PMU metadata.
- Static key initialization must stay consistent with bit numbering in feature macros.

## Test/build signals
- Build signal is successful compilation with one active `cpu_specs[]` definition and optional jump-label support.
- Runtime signals include correct CPU selection, correct `powerpc_base_platform`, and static branches reflecting the active CPU/MMU features.
