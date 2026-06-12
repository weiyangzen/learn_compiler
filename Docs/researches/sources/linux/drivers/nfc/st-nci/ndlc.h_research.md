# Research: sources/linux/drivers/nfc/st-nci/ndlc.h

## Purpose

This header declares the ST NDLC transport object and the API used by ST-NCI physical transports and the shared NCI core.

## Important APIs/Data Structures

- `struct llt_ndlc` stores PHY identity/ops, NCI device pointer, device pointer, power and hard-fault state, T1/T2 timers, timer-active flags, receive/send/ACK-pending queues, and state-machine work.
- `ndlc_open`, `ndlc_close`, `ndlc_send`, and `ndlc_recv` are runtime transport operations.
- `ndlc_probe` constructs an NDLC context and registers the shared ST-NCI core.
- `ndlc_remove` tears down timers, work, queues, and the shared core.

## Control Flow

The header itself has no runtime flow. It defines the lifecycle implemented in `ndlc.c`: probe from a bus driver, open/close from NCI core, send from NCI core, receive from IRQ path, and remove from bus-driver teardown.

## Dependencies

It includes kernel timer and sk_buff queue types through surrounding headers and references `struct nfc_phy_ops`, `struct nci_dev`, and `struct st_nci_se_status`.

## Integration Points

`i2c.c` and `spi.c` allocate NDLC through `ndlc_probe`. `core.c` stores `struct llt_ndlc *` in `struct st_nci_info` and calls open/close/send. Secure-element presence status is passed through probe into the shared core.

## Risks

The structure exposes queue and timer internals to all local files, so external mutation could bypass the state machine. `hard_fault` is shared between PHY write/read paths and NDLC logic, so callers need consistent error semantics. The API assumes a single upper NCI device per NDLC instance.

## Test/Build Signals

Build signals include all ST-NCI source files agreeing on `struct llt_ndlc` layout and function prototypes. Runtime tests should exercise probe/open/send/receive/close/remove sequencing from both I2C and SPI transports.
