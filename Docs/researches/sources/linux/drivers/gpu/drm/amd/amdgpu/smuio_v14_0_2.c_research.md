# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.c

## Purpose
`smuio_v14_0_2.c` implements SMUIO v14.0.2 callbacks for ROM offsets and a 64-bit GPU clock counter read from golden TSC registers.

## Important APIs/data structures
- Exports `smuio_v14_0_2_funcs`.
- Implements ROM index/data offset callbacks with `regROM_INDEX` and `regROM_DATA`.
- Implements `get_gpu_clock_counter` using `regGOLDEN_TSC_COUNT_UPPER` and `regGOLDEN_TSC_COUNT_LOWER`.

## Control flow
ROM callbacks return SOC15 offsets. The clock counter callback disables preemption, reads upper, lower, then upper again, re-reads lower if the upper half changed, re-enables preemption, and combines the values into a 64-bit counter.

## Dependencies
The file depends on AMDGPU core, `smuio_v14_0_2.h`, SMUIO 14.0.2 generated register headers, and Linux preemption control.

## Integration points
The function table supplies ROM access and GPU clock-counter reading to generic AMDGPU code through `amdgpu_smuio_funcs`.

## Risks
The counter read attempts to avoid rollover races but is not an atomic hardware latch. Preemption is disabled only on the local CPU, so MMIO ordering and hardware update timing remain important. Register layout is version-specific.

## Test/build signals
Build requires SMUIO 14.0.2 headers. Runtime signals include monotonic clock-counter reads and successful ROM offset use.
