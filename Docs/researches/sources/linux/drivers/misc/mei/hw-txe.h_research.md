# Research: sources/linux/drivers/misc/mei/hw-txe.h

## Purpose
`hw-txe.h` declares the TXE backend's private hardware structure, interrupt cause bits, runtime PM timeout, and public initialization/IRQ/aliveness APIs.

## Important APIs/Data Structures
`struct mei_txe_hw` stores TXE-private state: BAR mappings, aliveness and readiness register snapshots, emulated free slots, flattened interrupt-cause bitmask, and `wait_aliveness_resp`. The header defines `TXE_INTR_READINESS_BIT`, `TXE_INTR_ALIVENESS_BIT`, `TXE_INTR_OUT_DB_BIT`, and `TXE_INTR_IN_READY_BIT`, plus corresponding `BIT()` masks. It declares `mei_txe_dev_init()`, quick/thread IRQ handlers, and `mei_txe_aliveness_set_sync()`.

## Control Flow
The header has no executable flow. TXE probe code allocates devices through `mei_txe_dev_init()`, IRQ registration points to the declared handlers, and runtime PM or reset code can use the aliveness helper.

## Dependencies
It includes Linux IRQ return types, common `hw.h`, and TXE register definitions from `hw-txe-regs.h`. `to_txe_hw()` assumes the TXE-private area follows `struct mei_device` in the allocation performed by `mei_txe_dev_init()`.

## Integration Points
`hw-txe.c` implements all declarations. Shared MEI lifecycle code uses the `mei_hw_ops` installed during TXE device initialization. PCI/platform TXE glue outside this listed set supplies BAR mappings and IRQ setup.

## Risks
The interrupt bit numbers must match the flattened causes set by `hw-txe.c`; a mismatch would cause missed readiness, aliveness, input-ready, or output-doorbell processing. The appended-private-data cast requires consistent allocation layout.

## Test/Build Signals
Compilation validates declarations against `hw-txe.c`. Runtime validation appears as successful TXE probe, interrupt delivery, aliveness wait completion, and MEI client enumeration.
