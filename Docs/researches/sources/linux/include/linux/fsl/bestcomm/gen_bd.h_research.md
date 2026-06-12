# Research: sources/linux/include/linux/fsl/bestcomm/gen_bd.h

## Purpose
`gen_bd.h` declares generic BestComm buffer descriptor task wrappers for RX/TX workloads and PSC-specific convenience setup.

## Important APIs/Data Structures
`struct bcom_gen_bd` contains a status word and buffer physical address. APIs include `bcom_gen_bd_rx_init()`, `bcom_gen_bd_rx_reset()`, `bcom_gen_bd_rx_release()`, `bcom_gen_bd_tx_init()`, `bcom_gen_bd_tx_reset()`, `bcom_gen_bd_tx_release()`, plus `bcom_psc_gen_bd_rx_init()` and `bcom_psc_gen_bd_tx_init()` for PSC users.

## Control Flow
Drivers initialize generic RX/TX tasks with queue length, FIFO address, initiator, priority, and buffer sizing, then use the common BestComm queue helpers to submit/retrieve descriptors.

## Dependencies
It depends on `struct bcom_task`, `phys_addr_t`, and BestComm initiator/priority definitions from the broader BestComm headers.

## Integration Points
Serial/PSC or other platform drivers use this as a task-specific layer over the BestComm core.

## Risks
Wrong initiator or priority selection can route DMA triggers incorrectly. Buffer sizes and FIFO addresses must be matched to the target peripheral.

## Test/Build Signals
Generic BD user builds, PSC RX/TX traffic, ring reset, descriptor status handling, and release paths validate this header.
