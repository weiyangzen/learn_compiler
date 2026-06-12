# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod.h

## Purpose
`omap_hwmod.h` defines the contract for describing OMAP on-chip hardware modules, their interconnect links, PRCM metadata, sysconfig capabilities, flags, lifecycle states, and the public hwmod API consumed by SoC data files and OMAP integration code.

## Important APIs/data structures
- Core description structs:
  - `struct omap_hwmod_rst_info` describes named reset lines and bit positions.
  - `struct omap_hwmod_opt_clk` models optional clocks exposed alongside the main functional clock.
  - `struct omap_hwmod_omap2_firewall` stores OMAP2/3 firewall metadata for OCP links.
  - `struct omap_hwmod_ocp_if` models an interconnect edge with master/slave hwmods, interface clock, firewall data, access users, and flags.
  - `struct omap_hwmod_class_sysconfig` describes revision/sysconfig/sysstatus offsets plus supported idle, reset, wakeup, and autoidle semantics.
  - `struct omap_hwmod_omap2_prcm` and `struct omap_hwmod_omap4_prcm` hold SoC-family PRCM register metadata.
  - `struct omap_hwmod_class` defines per-IP-type callbacks and shared sysconfig behavior.
  - `struct omap_hwmod` is the main per-module object containing names, class, PRCM data, clocks, runtime state, reset lines, interconnect bookkeeping, and internal caches.
- Bitfield macros define sysconfig register layouts (`SYSC_TYPE1_*`, `SYSC_TYPE2_*`, `SYSC_TYPE3_*`), reset status bits, idle mode encodings, OCP interface users/flags, hwmod feature flags, and internal lifecycle states.
- Public API declarations include lookup/iteration, range parsing, dynamic module initialization, runtime state transitions, register I/O helpers, hardreset control, class iteration, postsetup-state control, top-level init, SoC-specific init entry points, and `omap_hwmod_register_links()`.

## Control flow
- This header does not execute logic, but it shapes control flow in the implementation:
  - Static SoC files instantiate `struct omap_hwmod` and `struct omap_hwmod_ocp_if` records using these definitions.
  - `omap_hwmod.c` drives modules through `_HWMOD_STATE_UNKNOWN -> REGISTERED -> INITIALIZED -> ENABLED/IDLE/DISABLED`.
  - Callers use the declared public functions to register link arrays, run one-time init, and transition modules during runtime PM or boot-time setup.

## Dependencies
- Includes Linux kernel basics: `kernel.h`, `init.h`, `list.h`, `ioport.h`, and `spinlock.h`.
- Forward declarations or externs connect it to clock framework types, `omap_device`, DT nodes, `ti_sysc_module_data`, and SoC-specific sysconfig bit-layout descriptors such as `omap_hwmod_sysc_type1` and `omap34xx_sr_sysc_fields`.

## Integration points
- All listed data files in this work item depend on this header to declare class tables, per-module metadata, flags such as `HWMOD_16BIT_REG` and `HWMOD_BLOCK_WFI`, and OCP link descriptors.
- `ti-sysc` uses the declared dynamic API `omap_hwmod_init_module()` and the sysconfig data structures to reconcile DT-derived modules with hwmod state.
- OMAP core code and device code depend on the exported enable/idle/shutdown/reset interfaces instead of embedding PRCM details directly in drivers.

## Risks
- The header exposes many low-level flags and partially internal fields inside `struct omap_hwmod`; misuse in static data can silently change boot behavior because validation is mostly runtime.
- Comments document temporary and deprecated fields such as `parent_hwmod` and post-setup state handling, which signals architectural debt.
- Static data depends on matching bit macros and sysconfig flags exactly to hardware; incorrect offsets or idle capability encodings will compile cleanly but break reset or PM behavior at runtime.

## Test/build signals
- Compile-time signals are strong here: all SoC data files and `omap_hwmod.c` must agree on struct layouts, extern declarations, and macro names.
- There are no tests in the header; verification is indirect through successful kernel build and runtime behavior of module registration, reset, and PM transitions on OMAP hardware.
