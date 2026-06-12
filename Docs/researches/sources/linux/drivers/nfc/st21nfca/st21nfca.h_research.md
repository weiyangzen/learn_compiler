# Research: sources/linux/drivers/nfc/st21nfca/st21nfca.h

## Purpose

This header defines ST21NFCA private constants, state structures, vendor command IDs, and exported interfaces shared by the HCI core, I2C PHY, DEP, secure-element, and vendor-command files.

## Important APIs/Data Structures

- Framing constants define LLC overhead, max payload, command headroom, and device-management gates.
- `enum st21nfca_state` tracks cold/ready states.
- `struct st21nfca_se_status`, `st21nfca_vendor_info`, `st21nfca_dep_info`, `st21nfca_se_info`, and `st21nfca_hci_info` hold cross-module state.
- Vendor subcommand enum values define the userspace-facing ST vendor command ABI.
- Function declarations expose HCI probe/remove, DEP helpers, SE helpers, loopback event handling, and vendor registration.

## Control Flow

The header has no runtime control flow. It establishes the shared contracts used by transport probe, HCI ops, DEP protocol handling, SE event handling, and vendor command dispatch.

## Dependencies

It depends on NFC HCI and LLC types, timers, completions, workqueues, mutexes, sk_buffs, and NFC secure-element callback types through included kernel/NFC headers.

## Integration Points

All local ST21NFCA files include this header. The I2C transport fills `struct st21nfca_se_status` and calls `st21nfca_hci_probe`; the shared core initializes and uses `struct st21nfca_hci_info`; DEP/SE/vendor modules mutate their substructures.

## Risks

The header centralizes state used from timers, workqueues, callbacks, and IRQ receive paths, so field initialization order is critical. Vendor subcommand values are ABI-relevant. Framing constants must stay aligned with I2C byte-stuffing and CRC logic.

## Test/Build Signals

Build signals include all ST21NFCA objects agreeing on structure layout and prototypes. Runtime signals include successful HCI probe/remove, DEP initialization, SE initialization, vendor command registration, and correct PHY headroom/tailroom sizing.
