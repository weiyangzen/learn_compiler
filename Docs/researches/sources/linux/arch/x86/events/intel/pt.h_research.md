# Research: sources/linux/arch/x86/events/intel/pt.h

## Purpose
`pt.h` is the local Intel PT driver header. It defines the PMU-owned data structures used by `pt.c` to represent ToPA entries, per-PMU cached hardware capabilities, perf AUX buffer bookkeeping, address filters, and per-CPU tracing state.

## Important APIs/Data Structures
- `TOPA_PMI_MARGIN` and `TOPA_SHIFT` capture PT-specific buffer constants; `sizes()` converts a ToPA size encoding into bytes.
- `struct topa_entry` models the hardware ToPA descriptor layout, including `end`, `intr`, `stop`, `size`, and 40-bit `base` fields.
- `struct pt_pmu` embeds `struct pmu` and caches CPUID capability registers plus timing and VMX-related booleans.
- `struct pt_buffer` is the core AUX buffer descriptor. It tracks linked ToPA tables, current region position, logical head/data size, snapshot versus overwrite mode, marker positions, wrap state, and the perf-supplied backing pages.
- `PT_FILTERS_NUM`, `struct pt_filter`, and `struct pt_filters` define the software representation of RTIT IP-range filters and the encoded control-field bits that map into `RTIT_CTL`.
- `struct pt` is the per-CPU runtime context, holding the current `perf_output_handle`, last programmed filters, lockless state flags for NMI/pause/resume coordination, VMX state, and cached output MSR values.

## Control Flow
- The header itself contains no executable control flow, but it shapes the logic in `pt.c`.
- `struct pt_pmu` is allocated as a static singleton and initialized during `pt_pmu_hw_init()` and `pt_init()`.
- Each CPU owns one `struct pt` via `DEFINE_PER_CPU`, and start/stop/PMI paths mutate that object locklessly.
- `struct pt_buffer` is allocated in `pt_buffer_setup_aux()`, populated either for single-range output or for linked ToPA tables, consumed by start/stop/PMI code, and freed in `pt_buffer_free_aux()`.
- `struct pt_filters` is allocated per event in `pt_addr_filters_init()`, filled from perf address-filter ranges during sync, and compared against cached per-CPU filter state to avoid redundant MSR writes.

## Dependencies
- Depends on surrounding kernel types and interfaces such as `struct pmu`, `struct perf_output_handle`, `struct list_head`, `local_t`, and `local64_t`.
- Encodes hardware-defined PT concepts from Intel RTIT/ToPA architecture, but leaves register constants and control-bit definitions to the broader x86 PT headers included by `pt.c`.

## Integration Points
- Serves as the private contract between `pt.c` helpers that manage buffer topology, filter synchronization, and PMU registration.
- Defines the exported PMU capability cache format consumed by `intel_pt_validate_cap()` and `intel_pt_validate_hw_cap()`.
- Allows perf AUX code and PT interrupt handling to share a common view of buffer position and event state through `struct pt_buffer` and `struct pt`.

## Risks
- The `struct topa_entry` bitfield layout must match hardware exactly; compiler or type mismatches would corrupt PT output programming.
- `struct pt_buffer` mixes logical head tracking, physical table traversal, and perf-owned pages. Any future field misuse can desynchronize hardware state from perf AUX accounting.
- Lockless state in `struct pt` is sensitive to ordering assumptions in `pt.c`; adding fields or changing semantics without matching barriers could introduce PMI races.

## Test/Build Signals
- Build signals: successful compilation requires compatible kernel definitions for `struct pmu`, perf AUX types, and local counter primitives.
- Runtime signals are indirect: correct struct layouts are reflected by successful PT tracing, correct ToPA programming, working address filters, and absence of malformed AUX output.
