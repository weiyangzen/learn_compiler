# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_controlq.h

## Purpose

This private header defines IDPF control queue descriptor layout, flags, hardware state, MMIO region tracking, and low-level allocation prototypes used by control queue implementation files.

## Important APIs/Data Structures

- Constants: `IDPF_CTLQ_MAX_BUF_LEN`, `IDPF_CTRL_SQ_CMD_TIMEOUT`, descriptor access macros, and descriptor-unused calculation.
- `struct idpf_ctlq_desc` describes hardware control queue descriptors, including flags, opcode, data length, return/status, virtchnl cookie fields, and direct/indirect parameters.
- Flag macros define DD, CMP, ERR, FTYPE, RD, VFC, BUF, and HOST_ID bits.
- `struct idpf_mbxq_desc` provides a mailbox-specific descriptor view.
- `struct idpf_mmio_reg` and `struct idpf_hw` track mailbox, reset-status, LAN MMIO regions, PCI IDs, queue pointers, and the control queue list.
- Prototypes expose ring resource allocation/deallocation and DMA memory helpers.

## Control Flow

The header has no executable flow. Its macros are used by send/receive code to access descriptor slots and compute free ring space.

## Dependencies

It includes `<linux/slab.h>` and `idpf_controlq_api.h`. It relies on `idpf_mem.h` transitively for DMA memory structures and on kernel bit/mask helpers for descriptor flags.

## Integration Points

`idpf_controlq.c` uses descriptor definitions and macros for queue operation. `idpf_controlq_setup.c` uses `struct idpf_hw` and allocation prototypes. `idpf.h` embeds `struct idpf_hw` in `struct idpf_adapter`, linking control queue hardware state into the main driver.

## Risks

The descriptor layout must match hardware exactly; field size, endian annotation, or flag-bit mistakes would break mailbox communication. `IDPF_CTLQ_DESC_UNUSED()` relies on producer/consumer invariants with one descriptor left unused. `struct idpf_hw` contains mapped MMIO pointers, so lifetime and mapping correctness matter for all register access.

## Test/Build Signals

Compiler type checking catches many layout/prototype mismatches. Runtime mailbox bring-up and bidirectional control queue traffic are the best validation that descriptor flags, address fields, and ring accounting match hardware expectations.
