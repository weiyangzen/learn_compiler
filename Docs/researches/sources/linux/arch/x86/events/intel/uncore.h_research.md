# Research: sources/linux/arch/x86/events/intel/uncore.h

## Purpose
`uncore.h` is the private contract for Intel uncore perf support. It defines the generic PMU/type/box abstractions, counter index conventions, freerunning-event encoding, topology metadata, helper accessors for MSR/PCI/MMIO register placement, and the cross-file function prototypes used by `uncore.c`, `uncore_discovery.c`, and platform-specific uncore implementations.

## Important APIs/Data Structures
- Counter model constants define generic, fixed, and freerunning slots: `UNCORE_PMC_IDX_MAX_GENERIC`, `UNCORE_PMC_IDX_FIXED`, `UNCORE_PMC_IDX_FREERUNNING`, and `UNCORE_PMC_IDX_MAX`.
- `struct uncore_plat_init` and `struct uncore_discovery_domain` describe platform entrypoints and optional discovery-table sources.
- `struct intel_uncore_type` is the key static descriptor for an uncore block: PMU name, counter counts/widths, control and counter register bases, access mode offsets, constraint tables, event descriptors, custom PMU template, ops, topology callbacks, and cleanup hooks.
- `struct intel_uncore_ops` defines the per-type hardware interface: box init/exit, box enable/disable, event enable/disable, counter read, event hw config, and constraint management.
- `struct intel_uncore_pmu` represents one perf-visible PMU instance, with a `struct pmu`, derived name, PMU index, per-die boxes, and collector CPU mask.
- `struct intel_uncore_box` is the per-die runtime state: active events, counter assignment state, hrtimer, hardware backing (`pci_dev`/`io_addr`), PMU pointer, tags, and flexible shared-register storage.
- `struct intel_uncore_extra_reg`, `struct uncore_event_desc`, `struct freerunning_counters`, `struct intel_uncore_topology`, and `struct pci2phy_map` support shared register allocation, sysfs event descriptions, freerunning counter metadata, platform topology mapping, and PCI bus-to-die lookup.
- Inline helpers compute access-mode-specific register addresses and capabilities, including `uncore_event_ctl()`, `uncore_perf_ctr()`, `uncore_fixed_ctr()`, `uncore_freerunning_counter()`, `check_valid_freerunning_event()`, `uncore_box_init()`, `uncore_event_to_pmu()`, and `uncore_event_to_box()`.

## Control Flow
- The header contains no direct control flow, but it determines the execution model used across the implementation:
- Platform files fill `struct intel_uncore_type` instances and point global `uncore_*_uncores` arrays at them.
- `uncore.c` allocates `struct intel_uncore_pmu` and `struct intel_uncore_box` from these type descriptions, then drives the ops callbacks through the inline accessors declared here.
- Freerunning event encoding helpers define how `uncore_pmu_event_init()` classifies events and how register offsets are derived without programmable control registers.
- Box state helpers encapsulate one-time init/exit transitions, enabling CPU hotplug logic to safely reference-count hardware initialization.

## Dependencies
- Depends on Linux kernel perf, PCI, hrtimer, MMIO, cpumask, and topology definitions.
- Shares macros and function prototypes with platform source files such as `uncore_snb.c`, `uncore_nhmex.c`, and server-class uncore implementations declared but not part of this subset.
- Includes `../perf_event.h`, which supplies perf/x86-specific extra-register helpers and event constraint machinery.

## Integration Points
- Serves as the common vocabulary for all Intel uncore source files in this directory.
- Provides the API boundary between the generic scheduler/runtime in `uncore.c` and specialized hardware-programming logic in platform files.
- Exposes discovery-related types and callbacks that `uncore_discovery.c` fills dynamically.
- Declares external arrays and init functions so `intel_uncore_init()` can select a platform-specific backend using only these shared abstractions.

## Risks
- The register-address helper inlines encode many hardware-specific conventions, including special cases such as CFL's 8th CBOX and pairwise control/counter spacing. Incorrect edits here would affect many platforms at once.
- `struct intel_uncore_type` is overloaded: it carries static metadata, runtime PMU allocations, discovery topology, and cleanup callbacks. Misunderstanding ownership can lead to leaks or invalid frees.
- Freerunning event encoding relies on a synthetic `event=0xff` plus umask conventions. Changes must remain consistent with both generic code and custom legacy PMUs.
- Flexible `shared_regs[]` usage assumes platform files allocate the correct `num_shared_regs`; off-by-one mistakes become memory corruption.

## Test/Build Signals
- Build signals: the header is a central dependency for multiple uncore source files, so type or prototype breakage will surface broadly during compilation.
- Runtime signals: correct inline register computations are reflected by working PMU registration, event programming, fixed/freerunning counter reads, and clean CPU hotplug behavior across MSR/PCI/MMIO backends.
