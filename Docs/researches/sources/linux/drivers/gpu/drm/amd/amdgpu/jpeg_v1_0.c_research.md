# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.c

## Purpose
This file implements JPEG v1.0 decode ring support for the amdgpu VCN 1.0 era. It provides early/software initialization helpers, ring command emission, an explicit command-submission parser, IRQ processing, and the VCN/JPEG power-use workaround needed when the JPEG decode ring shares power sequencing with VCN 1.0 decode and encode rings.

## Important APIs/Data Structures
- `jpeg_v1_0_early_init()`, `jpeg_v1_0_sw_init()`, `jpeg_v1_0_sw_fini()`, and `jpeg_v1_0_start()` are exported through the header and used by higher-level VCN/JPEG setup.
- `jpeg_v1_0_decode_ring_vm_funcs` is the ring function table for `AMDGPU_RING_TYPE_VCN_JPEG`.
- `jpeg_v1_dec_ring_parse_cs()` validates user IB packet pairs against `JPEG_V1_*` allowed register ranges.
- Ring emitters include fence/trap, IB, VM flush, register wait, register write, nop, and start/end command helpers.
- `jpeg_v1_0_ring_begin_use()` coordinates JPEG work with VCN 1.0 rings via `vcn1_jpeg1_workaround`.

## Control Flow
Early init declares one JPEG instance and one ring, then installs ring and IRQ callbacks. Software init registers JPEG trap source ID `126`, initializes the decode ring with MMHUB0, names it `jpeg_dec`, and records the JPEG pitch register offset. `jpeg_v1_0_start()` programs the JRBC ring buffer registers for static mode, initializes the software write pointer from hardware, then patches a block of ring commands at the future submission area.

Command submission uses `jpeg_v1_dec_ring_parse_cs()` to walk the IB two dwords at a time, reject nonzero reserved fields or unsupported condition codes, allow the main JPEG register range, and otherwise allow only specific type/register combinations. Fence emission writes the sequence to GPCOM data, programs memory write/read BARs, triggers the JPEG command path, waits through conditional packets, and emits a trap. IB emission programs VMID, IB address and size, ring readback BARs, and a status wait.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_jpeg.h`, `amdgpu_cs.h`, `soc15.h`, `soc15d.h`, `vcn_v1_0.h`, the v1 register offset/mask headers, and `jpeg_v1_0.h`. It uses generic ring helpers, GMC TLB flush emission, VCN v1 power callbacks, and amdgpu fence processing.

## Integration Points
The ring is initialized through `amdgpu_ring_init()` and consumed by the scheduler and JPEG decode test helpers. IRQ handling calls `amdgpu_fence_process()` on the JPEG decode ring. Begin/end use callbacks integrate with VCN v1 power management; the begin path waits for related VCN decode/encode rings to empty before changing power state.

## Risks
The parser is security-sensitive because it gates user-provided JPEG packets; allowed register lists must stay aligned with hardware needs and must not accidentally permit unsafe writes. The ring patch area depends on `ring->max_dw * amdgpu_sched_hw_submission` and extra ring bytes, so sizing errors can corrupt command streams. The trap source is the raw value `126`, making it less self-documenting than later ivsrcid constants.

## Test/Build Signals
Build signals include successful references to VCN 1.0 register names and packet macros. Runtime signals include successful ring init, `amdgpu_jpeg_dec_ring_test_ring`/`test_ib` operation through the ring table, valid CS parser rejection of malformed packets, and fence completion on JPEG trap interrupts.
