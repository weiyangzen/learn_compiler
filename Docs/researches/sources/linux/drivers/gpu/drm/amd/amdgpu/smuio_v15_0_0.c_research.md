# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.c

## Purpose
`smuio_v15_0_0.c` provides a minimal SMUIO v15.0.0 callback table containing only a GPU clock counter reader.

## Important APIs/data structures
- Exports `smuio_v15_0_0_funcs`.
- Implements `get_gpu_clock_counter` using `regGOLDEN_TSC_COUNT_UPPER` and `regGOLDEN_TSC_COUNT_LOWER`.

## Control flow
The counter reader disables preemption, reads upper/lower/upper TSC halves, re-reads lower if the upper value changed during the read, re-enables preemption, and returns a combined 64-bit value.

## Dependencies
The file depends on AMDGPU core, its matching SMUIO v15.0.0 generated register headers, and Linux preemption control.

## Integration points
The exported function table is selected by ASIC setup when SMUIO v15.0.0 clock counter support is needed.

## Risks
No ROM or topology callbacks are present in this table. The rollover handling reduces but does not fully document all hardware latch assumptions. Register layout is v15.0.0-specific.

## Test/build signals
Build requires SMUIO 15.0.0 generated headers. Runtime signal is monotonic, plausible GPU clock counter values through the generic SMUIO callback.
