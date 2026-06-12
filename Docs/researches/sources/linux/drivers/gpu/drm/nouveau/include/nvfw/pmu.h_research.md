# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/pmu.h

## Purpose
- Defines PMU firmware argument, initialization message, and ACR command/message layouts used by Nouveau.
- Provides unit IDs and command type constants for communicating with PMU firmware.

## Important APIs/Data Structures
- `struct nv_pmu_args` carries PMU frequency, trace buffer location, security flags, and GC6 context DMA details.
- `struct nv_pmu_init_msg` describes firmware-provided queues, debug entry point, and software-managed area.
- ACR command/message structures cover WPR region initialization, single-falcon bootstrap, and multiple-falcon bootstrap with reset and VA/WPR fields.
- Unit constants identify INIT and ACR PMU queues/messages.

## Control Flow
- This header has no local control flow.
- Host code fills command structures, sends them to PMU firmware queues, and decodes corresponding message structures when firmware responds.

## Dependencies
- Depends on `struct nvfw_falcon_cmd` and `struct nvfw_falcon_msg` definitions from the broader firmware command layer.
- Uses fixed-width integer and boolean types from kernel headers included by consumers.

## Integration Points
- Integrates PMU firmware with ACR-managed secure falcon bootstrapping and trace/GC6 setup.
- Queue info from the init message informs later command/message queue routing.

## Risks
- Command structure layout is firmware ABI; any padding or field-order changes can break PMU communication.
- Reset flags and falcon masks are security and lifecycle sensitive.
- Trace and GC6 DMA address split fields require consistent high/low/offset interpretation.

## Test/Build Signals
- Build success validates that consumers include the needed falcon command definitions first.
- Runtime signals include PMU init messages, queue discovery, ACR command completions, and error codes for WPR/bootstrap failures.
