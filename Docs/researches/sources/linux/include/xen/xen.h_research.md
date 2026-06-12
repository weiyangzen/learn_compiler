# Research: sources/linux/include/xen/xen.h

## Purpose
`include/xen/xen.h` defines Linux-side Xen domain-type detection, PVH/PV/HVM predicates, initial-domain detection, unpopulated-page allocation wrappers, and a few Xen-specific platform declarations.

## Important APIs/data structures
- `enum xen_domain_type` distinguishes native, PV, and HVM execution.
- `xen_domain_type`, `xen_pvh`, and `xen_start_flags` expose boot-detected Xen state.
- Predicates include `xen_domain()`, `xen_pv_domain()`, `xen_hvm_domain()`, `xen_pvh_domain()`, and `xen_initial_domain()`.
- `pvh_start_info`, `xen_prepare_pvh()`, and `xen_pv_evtchn_do_upcall()` support PVH/PV boot and event handling.
- `xen_alloc_unpopulated_pages()` and `xen_free_unpopulated_pages()` either use Xen unpopulated allocation or ballooned pages depending on config.

## Control flow
Early Xen detection sets global domain type and start flags. Subsystems branch through inline predicates to select native, PV, HVM, PVH, or Dom0 behavior. Page allocation wrappers hide whether unpopulated pages come from the dedicated allocator or balloon fallback.

## Dependencies
The header depends on Linux types, x86 CPU feature detection for `X86_FEATURE_XENPV`, Xen HVM start-info definitions, and optional balloon, ACPI, memory hotplug, and Dom0 config symbols.

## Integration points
It is the common Linux include for deciding whether Xen-specific code should run across boot, memory, block I/O merge decisions, event channels, PVH preparation, and ACPI processor discovery.

## Risks
Incorrect domain predicates can enable PV-only operations on HVM/PVH or vice versa. Some stubs call `BUG()` when used in unsupported configurations, such as `xen_processor_present()` outside its intended Dom0 ACPI x86 build.

## Test/build signals
Build coverage includes Xen and non-Xen configs. Runtime signals include correct domain type detection, valid initial-domain checks from `SIF_INITDOMAIN`, and successful unpopulated or ballooned page allocation.
