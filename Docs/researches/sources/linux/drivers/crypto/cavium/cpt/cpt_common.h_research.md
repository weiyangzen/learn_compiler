# Research: sources/linux/drivers/crypto/cavium/cpt/cpt_common.h

## Purpose
- Central shared header for the CPT PF/VF drivers, collecting PCI IDs, device flags, mailbox opcodes, 81xx register offsets, and inline 64-bit CSR accessors.

## Important APIs/Data Structures
- Defines the device IDs, readiness/SR-IOV/VF-driver flags, and mailbox timeout constants used across the CPT stack.
- `enum vftype`, `enum cpt_mbox_opcode`, and `struct cpt_mbox` describe the PF/VF mailbox protocol.
- The `CPTX_PF_*` and `CPTX_VQX_*` macros are the canonical register offset definitions for PF and VF register blocks.
- `cpt_write_csr64()` and `cpt_read_csr64()` are the common MMIO helpers used by PF, VF, mailbox, and queue code.

## Control Flow
- Header-only file: no runtime control flow beyond inline CSR accesses and flag-checking macros.
- It mainly provides the symbolic namespace used by every CPT implementation file.

## Dependencies
- Includes `<linux/pci.h>`, `<linux/delay.h>`, `<asm/byteorder.h>`, and `cpt_hw_types.h`.
- `cpt_hw_types.h` also includes this header, so include guards are part of the design and prevent recursive expansion.

## Integration Points
- Every CPT PF/VF source file in this subset depends on this header’s register map and mailbox definitions.
- The register offset macros are consumed together with the bitfield unions in `cpt_hw_types.h`.

## Risks
- The register macros are specific to the 81xx layout; portability to other CPT generations depends on keeping this mapping aligned with hardware.
- The mailbox protocol is minimal and synchronous, so any mismatch between PF and VF expectations shows up as timeouts or silent misconfiguration.

## Test/Build Signals
- Build signal: successful compilation across PF and VF code proves the common register and mailbox namespace is internally consistent.
- Runtime signal: all CPT CSR programming, mailbox handshakes, and queue register updates depend on these offsets and helpers being correct.
