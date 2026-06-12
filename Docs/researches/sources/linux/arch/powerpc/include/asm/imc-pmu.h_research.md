# Research: sources/linux/arch/powerpc/include/asm/imc-pmu.h

## Purpose
Defines data structures and constants for PowerPC In-Memory Collection PMUs, including thread, core, nest, and trace IMC variants. It is the contract used by perf IMC registration code.

## Important APIs/Data Structures
- Compatibility strings `IMC_DTB_COMPAT` and `IMC_DTB_UNIT_COMPAT` identify IMC device-tree nodes.
- `struct imc_mem_info`, `struct imc_events`, `struct trace_imc_data`, `struct imc_pmu`, and `struct imc_pmu_ref` model counter memory, event metadata, trace-record layout, PMU registration state, and reference tracking.
- Macros like `THREAD_IMC_LDBAR_MASK`, `THREAD_IMC_ENABLE`, `TRACE_IMC_ENABLE`, and trace-record extraction helpers define the low-level hardware format.
- Exported functions include `init_imc_pmu()`, `thread_imc_disable()`, `get_max_nest_dev()`, and `unregister_thread_imc()`.

## Control Flow
- Device-tree parsing discovers compatible IMC units and uses `init_imc_pmu()` to register them with perf.
- PMU instances carry attribute groups, event metadata, and counter-memory mapping information for later perf operations.
- Trace IMC consumers parse 64-byte trace records using the documented field layout and helper masks.

## Dependencies
- Depends on perf, OF, MMIO, OPAL, and slab infrastructure.
- Domain and type enumerations align with the out-of-line perf IMC implementation.

## Integration Points
- Perf PMU registration and event enumeration are the main consumers.
- OPAL/device-tree discovery provides the hardware description and backing counter memory.

## Risks
- Counter memory can be either firmware-mapped or kernel-allocated, so ownership and lifetime must stay consistent.
- Trace-record parsing depends on exact field layout and timebase validation.

## Test/Build Signals
- Compile-time coverage follows IMC PMU support.
- Runtime validation needs PMU registration, event reads, thread disable/unregister paths, and trace-record parsing.
