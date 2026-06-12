# Research: sources/linux/drivers/crypto/intel/keembay/ocs-aes.h

## Purpose
This header defines the internal contract between the Keem Bay AES/SM4 Crypto API glue (`keembay-ocs-aes-core.c`) and the low-level hardware implementation (`ocs-aes.c`).

## Important APIs/Data Structures
- Enumerations define the hardware-facing vocabulary: `enum ocs_cipher`, `enum ocs_mode`, and `enum ocs_instruction`.
- `struct ocs_aes_dev` carries the shared device context: list linkage, `struct device *`, IRQ, MMIO base, completion, DMA error state, and crypto engine pointer.
- `struct ocs_dll_desc` describes a DMA-linked-list allocation by virtual address, DMA address, and size.
- Declares the exported helpers for key programming, generic cipher ops, GCM/CCM ops, SG-to-DMA-list conversion, and IRQ handling.

## Control Flow
- Core code includes this header to allocate `struct ocs_aes_dev`, fill request contexts with `struct ocs_dll_desc`, and invoke low-level operations.
- `ocs_aes_bypass_op()` is provided as an inline convenience wrapper over `ocs_aes_op()` for DMA-only copy operations.

## Dependencies
- Relies on Linux DMA types and the presence of `struct crypto_engine` and other kernel device/list/completion types through transitively included headers in users.
- Assumes both sides of the interface agree on mode and instruction enum values, since those are used directly as hardware encodings.

## Integration Points
- Private to the composite Keem Bay AES module; it is not a public UAPI or generic kernel crypto interface.
- The header is the architectural seam that lets the driver split high-level request logic from low-level register programming.

## Risks
- Because this is a thin internal ABI, any enum or structure layout drift between core and helper code would break behavior without compiler help unless both files are rebuilt together.
- The header exposes enough device internals that layering is weak; upper-layer code can become tightly coupled to low-level implementation details.

## Test/Build Signals
- Successful compilation of the composite `keembay-ocs-aes` object is the primary build signal.
- Runtime signal is indirect: all core-to-helper operations, including linked-list creation and IRQ completion, must work through the declared interface.
