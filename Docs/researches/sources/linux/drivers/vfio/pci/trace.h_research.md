# Research: sources/linux/drivers/vfio/pci/trace.h

## Purpose
This header defines VFIO PCI tracepoints for mmap and fault paths related to NVIDIA GPU/NPU memory mappings.

## Important APIs/Data Structures
- `TRACE_SYSTEM vfio_pci` sets the tracepoint subsystem.
- `TRACE_EVENT(vfio_pci_nvgpu_mmap_fault)` records device name, host physical address, userspace address, and fault result.
- `TRACE_EVENT(vfio_pci_nvgpu_mmap)` records mmap host/user address, size, and return code.
- `TRACE_EVENT(vfio_pci_npu2_mmap)` records equivalent NPU2 mmap data.

## Control Flow
Tracepoint users include this header with tracepoint definitions enabled. Each event copies fields from arguments into the trace entry and formats them through `TP_printk`. The final include of `trace/define_trace.h` materializes the tracepoint definitions.

## Dependencies
It depends on Linux tracepoint infrastructure and PCI device naming through `dev_name(&pdev->dev)`. `TRACE_INCLUDE_PATH` points back to `drivers/vfio/pci` for generated trace includes.

## Integration Points
VFIO PCI mmap implementations can emit these tracepoints around GPU/NPU mappings and faults. The file is shared by tracing users rather than by one specific vendor driver in this work item.

## Risks
Tracepoint ABI names and fields are visible to tracing tooling, so renaming or changing fields can break scripts. The include guard and `TRACE_HEADER_MULTI_READ` pattern must stay compatible with kernel trace generation.

## Test/Build Signals
Build success requires tracepoint generation to find `trace.h` through the include path. Runtime validation is enabling `vfio_pci:*` events in ftrace/perf and observing mmap/fault records with expected addresses and return codes.
