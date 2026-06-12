# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_offset.h

## Purpose

This generated AMDGPU ASIC register header provides register offsets and base-index constants for MP 14.0.2 management-processor registers. It maps symbolic register names to encoded offsets; companion shift/mask headers describe fields inside those registers.

The file covers three address blocks: `mp_SmuMp1_SmnDec`, `mp_SmuMpASP_SmnDec`, and `Mp1MmioPublic_SmuMp1Pub_CruDec`.

## Important APIs/Data Structures

The public API is a set of preprocessor macros:

- Header guard: `_mp_14_0_2_OFFSET_HEADER`.
- `regMP1_SMN_C2PMSG_0` through `regMP1_SMN_C2PMSG_127` map a contiguous MP1 C2P message range from `0x0040` through `0x00bf`, each with `_BASE_IDX` value `1`.
- MP1 interrupt and utility registers include `regMP1_SMN_IH_CREDIT` at `0x0140`, `regMP1_SMN_IH_SW_INT` at `0x0141`, `regMP1_SMN_IH_SW_INT_CTRL` at `0x0142`, `regMP1_SMN_FPS_CNT` at `0x0143`, and `regMP1_SMN_PUB_CTRL` at `0x0144`, all using base index `1`.
- `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH31` map `0x01c0` through `0x01df`, also with base index `1`.
- `regMPASP_SMN_C2PMSG_*` adds MPASP message registers on base index `0`, including ranges `32-39`, `60-89`, and selected high indices `100-103`, `109`, `115`, and `116`.
- `regMPASP_SMN_IH_CREDIT`, `regMPASP_SMN_IH_SW_INT`, and `regMPASP_SMN_IH_SW_INT_CTRL` mirror the interrupt-helper offsets at `0x0140` through `0x0142` on MPASP base index `0`.
- `regMP1_CRU1_MP1_FIRMWARE_FLAGS` maps public CRU firmware flags at offset `0x4009` with base index `7`.

The address block comments note base address `0x0` for SMN blocks and `0x3b00000` for the public CRU block.

## Control Flow

There is no executable control flow. Inclusion makes address constants available to register-access helpers. The runtime sequence that uses this file is normally: choose the ASIC-specific register name, combine its offset with the matching `_BASE_IDX`, access the hardware register through AMDGPU MMIO/SMN helpers, then decode fields using `mp_14_0_2_sh_mask.h`.

The register order in the file mirrors hardware address order and is important for humans and generators, but the C preprocessor treats each macro independently.

## Dependencies

The header has no includes and requires only the preprocessor. Its practical dependencies are the matching MP 14.0.2 shift/mask header and the driver register-access layer that interprets base indices. Consumers must not treat `_BASE_IDX` as a raw address; it selects a register base known to the AMDGPU infrastructure.

## Integration Points

This file integrates MP 14.0.2 hardware register descriptions with driver code that sends commands or data through MP1 and MPASP C2P mailboxes, services software interrupts, reads counters, and exchanges scratch data with firmware.

The MP1 and MPASP namespaces are both present, so integration code must choose the correct register family. `regMP1_*` and `regMPASP_*` may share numeric offsets but use different base indices and different hardware blocks.

## Risks

The most visible table irregularity is `regMPASP_SMN_C2PMSG_119_BASE_IDX` appearing without a matching `regMPASP_SMN_C2PMSG_119` offset macro in the local MPASP section. Code that expects both macros for every register would fail to compile for C2PMSG 119, and generators or validators should flag this asymmetry.

Generation mismatch is another risk. MP 14.0.2 has MPASP coverage and `MP1_SMN_PUB_CTRL` that are not identical to every neighboring MP generation; using the wrong offset header can compile but point register writes at the wrong block.

Because the file does not encode access width, side effects, or sequencing rules, callers must obtain those from firmware/hardware protocols. Mailbox and interrupt registers may be side-effectful when read or written.

## Test/Build Signals

Compile coverage should catch missing macros referenced by driver code, including the unmatched MPASP C2PMSG 119 address if anything tries to use it. Static validation can compare each `reg...` macro against the corresponding field macros in `mp_14_0_2_sh_mask.h`, check monotonic ranges, and verify base indices by address block.

Runtime signals are successful MP1/MPASP firmware mailbox transactions, interrupt credit and acknowledgement behavior, scratch register exchange, and firmware flag reads on MP 14.0.2 hardware or a register-accurate simulator.
