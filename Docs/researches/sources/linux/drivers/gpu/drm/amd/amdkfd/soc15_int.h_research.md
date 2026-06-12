# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/soc15_int.h

## Purpose

This header defines interrupt source IDs and bitfield extractors for SOC15-era KFD interrupt handling. It translates raw interrupt handler entries into client, source, ring, VMID, PASID, node, and context fields.

## Important APIs and Data Structures

- Interrupt source constants include CP end-of-pipe, CP bad opcode, SQ interrupt message, VMC fault, UTCL2 poison, SDMA trap, and SDMA ECC IDs.
- SOC21-specific SDMA trap and ECC source IDs are also defined.
- Extractor macros such as `SOC15_CLIENT_ID_FROM_IH_ENTRY(entry)`, `SOC15_SOURCE_ID_FROM_IH_ENTRY(entry)`, `SOC15_PASID_FROM_IH_ENTRY(entry)`, and `SOC15_CONTEXT_ID*_FROM_IH_ENTRY(entry)` decode little-endian 32-bit IH dwords.
- The header includes `soc15_ih_clientid.h` for client ID definitions.

## Control Flow

There is no executable flow. Interrupt processing code includes this header, checks source constants against decoded IH entries, and uses the macros to route interrupts to KFD event, trap, SDMA, VM fault, and poison handling paths.

## Dependencies

The macros depend on `le32_to_cpu()` and on raw IH entries being addressable as an array of 32-bit little-endian words with fields at indices 0, 3, 4, 5, 6, and 7.

## Integration Points

KFD SOC15 and later interrupt processing files use these constants and extractors to parse AMDGPU interrupt ring entries. VM fault paths can feed PASID and node information into KFD process/SVM handling. SDMA and SQ interrupt paths use the source IDs for dispatch.

## Risks

The macros encode hardware layout assumptions. If an ASIC generation changes IH entry layout or source IDs, using these macros on the wrong entry type can misroute faults or traps. The macros do not validate entry length or pointer validity.

## Test and Build Signals

Compile coverage requires `soc15_ih_clientid.h` and endian helpers. Runtime validation should compare decoded IH fields with known interrupt traces for CP, SQ, VMC, and SDMA sources on SOC15/SOC21 hardware.
