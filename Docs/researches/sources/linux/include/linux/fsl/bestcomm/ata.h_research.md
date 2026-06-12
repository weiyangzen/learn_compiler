# Research: sources/linux/include/linux/fsl/bestcomm/ata.h

## Purpose
`ata.h` declares the BestComm task interface specialized for ATA transfers on MPC52xx-class hardware.

## Important APIs/Data Structures
`struct bcom_ata_bd` defines an ATA buffer descriptor with status, source physical address, and destination physical address. APIs are `bcom_ata_init()`, `bcom_ata_rx_prepare()`, `bcom_ata_tx_prepare()`, `bcom_ata_reset_bd()`, and `bcom_ata_release()`.

## Control Flow
An ATA driver initializes a BestComm task with queue and buffer sizing, prepares RX or TX descriptors before transfer, resets descriptors as needed, and releases the task during teardown.

## Dependencies
It depends on `struct bcom_task` from the BestComm core and kernel integer types supplied by includers.

## Integration Points
ATA platform drivers integrate this header with BestComm task management and DMA descriptor queues.

## Risks
Source/destination physical addresses and descriptor status fields must match BestComm expectations. Queue length and maximum buffer size need to match hardware and driver assumptions.

## Test/Build Signals
Builds of ATA BestComm users, DMA transfer setup, RX/TX preparation, descriptor reset, and release paths validate the interface.
