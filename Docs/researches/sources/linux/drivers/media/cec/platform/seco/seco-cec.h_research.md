# Research: sources/linux/drivers/media/cec/platform/seco/seco-cec.h

## Purpose
This header defines the SECO embedded-controller command protocol, SMBus I/O register addresses, firmware minimum, CEC/IR register addresses, and status/enable bit masks.

## Important APIs/Data Structures
It defines device constants such as `SECOCEC_DEV_NAME`, `SECOCEC_LATEST_FW`, `SMBTIMEOUT`, I/O ports based at `BRA_SMB_BASE_ADDR`, the embedded controller address `SECOCEC_MICRO_ADDRESS`, CEC data/status registers, IR data fields, enable bits, and status masks for sent, received, NACK, overflow, and error states.

## Control Flow
The header has no executable control flow. It provides the constants consumed by `seco-cec.c` for SMBus transactions, IRQ dispatch, CEC message packing/unpacking, and IR decoding.

## Dependencies
It depends on kernel bit macros through including C files. The constants are tied to SECO board firmware and the raw I/O-port SMBus controller layout.

## Integration Points
`seco-cec.c` includes this header for all register access and protocol decoding. The Kbuild target uses both files as a single driver.

## Risks
Protocol constants must match firmware exactly. A typo in status bits or register offsets can break interrupt clears, CEC message transport, or IR decoding without compile-time detection.

## Test/Build Signals
Compilation confirms symbols are visible. Runtime signals include successful firmware-version reads from `SECOCEC_VERSION`, correct CEC status interpretation, and clean enable/disable of CEC and IR bits.
