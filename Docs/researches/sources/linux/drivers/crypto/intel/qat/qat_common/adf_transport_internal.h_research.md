# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_transport_internal.h

## Purpose
Defines the private in-memory transport model for QAT banks, rings, and debugfs state, plus the internal response handler and debug helper interfaces used inside the transport subsystem.

## Important APIs/data structures
Key structures are `struct adf_etr_ring_debug_entry`, `struct adf_etr_ring_data`, `struct adf_etr_bank_data`, and `struct adf_etr_data`. Important fields include the DMA base address, shared `inflights` counter, callback pointer, bank/ring numbering, threshold, interrupt masks, and tasklet used for response handling. Declares `adf_response_handler()` and conditional debugfs helpers.

## Control flow
The header itself does not execute logic. It defines the ownership graph used by `adf_transport.c`: devices own `adf_etr_data`, which owns banks, which own ring arrays and bank tasklets. Compile-time `#ifdef CONFIG_DEBUG_FS` selects either real debugfs functions or no-op inline stubs.

## Dependencies
Depends on `linux/interrupt.h`, `linux/spinlock_types.h`, and the public transport API from `adf_transport.h`.

## Integration points
Shared by transport implementation, transport debug support, and VF ISR code. The algorithm stacks never manipulate these structures directly but depend on them through ring pointers returned by the public API.

## Risks
The shared `atomic_t *inflights` field is intentionally aliased between corresponding TX and RX rings, so misuse or accidental duplication would break flow control. The header exposes many mutable fields to sibling implementation units, which keeps code simple but weakens encapsulation.

## Test/build signals
The main signal is successful compilation of all transport source files with consistent structure layouts. At runtime, correct callback dispatch and debugfs object lifetimes indirectly validate these definitions.
