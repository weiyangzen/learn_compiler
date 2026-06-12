# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dchubbub.h

## Purpose
`dchubbub.h` defines the common DCHUBBUB abstraction. HUBBUB is the shared data-fabric/display hub component responsible for DCHUB setup, VM context setup, DCC capability checks, watermarks, self-refresh/pstate controls, DET/compbuf allocation, CRB setup, arbiter programming, diagnostics, performance monitoring, and QoS forcing.

## Important APIs/data structures
Enums define DCC control modes, segment order, page-table depth, and page-table block size. `struct dcn_hubbub_wm_set` and `struct dcn_hubbub_wm` hold watermark registers for urgent, PTE/meta, self-refresh, DRAM/FCLK changes, retraining, and Z8 cases.

`struct dcn_hubbub_phys_addr_config`, `struct dcn_hubbub_virt_addr_config`, and `struct hubbub_addr_config` describe physical/virtual address apertures, GART page-table bounds, defaults, and fault addresses. State structs capture VM fault/debug registers and DET/compbuf register state. Latency structs support perf monitoring.

`struct hubbub_funcs` is the main vtable. It covers DCHUB/VM init, DCC support queries, watermark read/program/init, self-refresh and pstate controls, workarounds, DET/compbuf programming, CRB, request limits, MALL state, arbiter programming, DCHVM init, nested `perfmon` callbacks, and nested `qos` callbacks.

`struct hubbub` stores the function table, DC context, and RIOMMU activity flag.

## Control flow
Validation produces watermarks, DET/compbuf sizes, and arbiter registers. Commit initializes address contexts, programs watermarks and buffer allocation, toggles pstate/self-refresh controls around updates, and uses perfmon/QoS callbacks for diagnostics or tuning.

## Dependencies
The header includes `dc/dc_hw_types.h` and references DML2 arbiter register types, DCC surface parameters, watermark sets, swizzle enums, and DCHUB init data supplied by other DC headers.

## Integration points
`resource_pool` owns the single `hubbub`. HWSS and resource validation call HUBBUB for watermarks, DET, DCC, MALL, and VM setup. HUBP setup depends on HUBBUB-managed DLG/TTU/RQ and buffer decisions.

## Risks
Address aperture and VM programming are high risk because incorrect values can fault display memory accesses. The nested perfmon declaration contains a duplicated `start_measuring_memory_latencies` line in the source, which is a build risk. Watermark lowering must observe `safe_to_lower`.

## Test/build signals
Build signals include ASIC HUBBUB implementations and DML2 register type compatibility. Runtime signals include no VM faults, correct DCC enablement, stable watermarks, no underflow during pstate changes, correct DET allocation, and useful perfmon/QoS diagnostics.
