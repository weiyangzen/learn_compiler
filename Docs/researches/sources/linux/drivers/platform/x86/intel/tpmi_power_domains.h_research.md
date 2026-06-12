# Research: sources/linux/drivers/platform/x86/intel/tpmi_power_domains.h

## Purpose
Declares TPMI power-domain mapping helper APIs for other Intel platform drivers.

## Important APIs/Data Structures
Exports helper prototypes: `tpmi_get_linux_cpu_number()`, `tpmi_get_punit_core_number()`, `tpmi_get_power_domain_id()`, and `tpmi_get_linux_die_id()`. These convert between Linux CPU numbering, package/domain ids, die ids, and punit core ids.

## Control Flow
The header has no executable flow. Consumers call the helpers after `tpmi_power_domains.c` has initialized CPU hotplug-derived mappings.

## Dependencies
Uses a simple include guard and relies on implementation-side kernel topology/MSR data. Callers include it when they need TPMI domain-to-CPU translation.

## Integration Points
Used by TPMI SST code and potentially other TPMI feature drivers that need to associate TPMI register instances with Linux CPU topology.

## Risks
The header does not expose lifetime or readiness state. Consumers must handle negative return values for missing, invalid, or offline mappings.

## Test/Build Signals
Build signals are missing symbols or namespace/import issues. Runtime signals are correct lookup results for each package/domain after CPU online callbacks have run.
