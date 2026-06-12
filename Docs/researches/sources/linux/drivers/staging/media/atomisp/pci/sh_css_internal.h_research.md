# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_internal.h

## Purpose
`sh_css_internal.h` is the central private ABI header for AtomISP CSS host/SP/ISP coordination. It defines constants, command/event IDs, memory maps, pipeline/stage descriptors, queue layouts, host-to-SP communication blocks, and internal function prototypes.

## Important APIs/Data Structures
Major data structures include `struct sh_css_ddr_address_map`, `struct sh_css_ddr_address_map_size`, `struct ia_css_isp_parameter_set_info`, `struct sh_css_binary_args`, `struct sh_css_sp_config`, `struct sh_css_sp_pipeline`, `struct ia_css_frames_sp`, `struct sh_css_isp_stage`, `struct sh_css_sp_stage`, `struct sh_css_sp_group`, `struct sh_css_hmm_buffer`, `struct host_sp_communication`, and `struct host_sp_queues`. Important enums include binary order, host-to-SP commands, SP event types, stage types, port direction/type, and queue types.

## Control Flow
The header itself has no runtime control flow, but it encodes the control protocol: host commands move through `host2sp_command`, events use `enum sh_css_sp_event_type`, buffer and event traffic use circular queues, and pipeline execution is described by SP group/pipeline/stage records copied to DDR/SP memory. Inline print wrappers call `sh_css_printf` only when a callback is installed.

## Dependencies
It includes Linux build/math/varargs headers and many local CSS interfaces: input formatter/system, public CSS types, binary descriptors, firmware, legacy API, frame/3A/DVS/metadata structs, buffer queues, DMA, timers, and `sh_css_defs.h`. `static_assert()` checks depend on fixed-size macro definitions from those headers.

## Integration Points
This header is consumed by most private CSS host modules and is explicitly part of the firmware ABI for structs copied between host, SP, and ISP. Parameter code uses the DDR address maps and stage storage APIs. MIPI and SP code use host/SP communication and queue layouts. Public-ish helper prototypes expose stream parameter init, SP group/stage storage, UDS/crop updates, and pipeline lookup helpers.

## Risks
Many structs carry comments warning not to change layout because firmware expects exact object representations. Enum synchronization comments identify multiple external locations that must stay aligned for event handling. The broad include surface can create build fragility and circular dependencies, and compiler packing/alignment differences are mitigated only by static size checks.

## Test/Build Signals
The strongest build signals are `static_assert()` layout checks for DDR maps, HMM buffers, event masks, host/SP communication, and queues. Runtime signals are successful SP boot, queue traffic, parameter-set enqueue/dequeue, and frame/event handling across all pipe types.
