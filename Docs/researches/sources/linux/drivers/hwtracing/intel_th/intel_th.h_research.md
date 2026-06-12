# Research: sources/linux/drivers/hwtracing/intel_th/intel_th.h

## Purpose
`intel_th.h` is the internal contract for Intel Trace Hub controller, bus devices, switch/output/source drivers, resources, capabilities, and exported core helpers.

## Important APIs/data structures
- `struct intel_th_device` wraps a Linux `struct device` with TH type, resources, output metadata, host-mode state, quirks, and bus match name.
- `struct intel_th_output` records GTH port number/type, scratchpad bits, multiblock state, and active state.
- `struct intel_th_driver` defines bus driver callbacks for probe/remove, GTH switch operations, output operations, file operations, attributes, and source routing.
- `struct intel_th` stores the parent controller, subdevice array, hub pointer, resources, IRQ state, IDs, char-device major, and optional debug/module-work state.
- Inline helpers convert between parent/hub/controller objects and fetch typed resources.

## Control flow
The header shapes the lifecycle implemented in `core.c`: transport drivers allocate `struct intel_th`, the core creates `struct intel_th_device` children, bus drivers bind via `struct intel_th_driver`, and output/source helpers route calls through hub callbacks.

## Dependencies
It depends on Linux device, resource, IRQ, file-operation, and bit APIs. It is shared by Intel TH core, PCI transport, GTH, MSC, PTI/LPP, and STH files.

## Integration points
This is the central integration point for local Intel TH modules. Public-ish behavior is exported through declarations such as `intel_th_alloc()`, `intel_th_output_enable()`, `intel_th_trace_enable()`, and `intel_th_set_output()`.

## Risks
The object hierarchy is encoded in inline helpers: outputs are children of the switch, while switch/source devices are children of the controller device. Incorrect parentage breaks `to_intel_th()`, runtime-PM calls, and unassignment. Capability bits gate hardware quirks such as broken multiblock mode and MINTCTL availability.

## Test/build signals
All Intel TH modules compile against this header. Useful validation includes probing parent PCI devices, binding GTH/output/source drivers, verifying resource lookup for each subdevice, and testing host-mode and quirk-specific paths.
