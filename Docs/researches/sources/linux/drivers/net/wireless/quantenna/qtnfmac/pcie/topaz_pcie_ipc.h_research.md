# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_ipc.h

## Purpose
This header defines Topaz PCIe boot-state, BDA flag, descriptor, endian, firmware-upload, and host-address constants used by the Topaz transport.

## Important APIs/Data Structures
It defines BDA boot states such as `QTN_BDA_PCIE_INIT`, `QTN_BDA_FW_LOAD_RDY`, `QTN_BDA_FW_HOST_RDY`, `QTN_BDA_FW_TARGET_RDY`, `QTN_BDA_FW_QLINK_DONE`, `QTN_BDA_FW_RUNNING`, and failure states. It also defines BDA flags for MSI, flash boot, bootloader upload, host QLINK driver, and error bits. Descriptor macros cover TX validity, BD empty/wrap, length/offset extraction, DMA offset errors, endian detection values, and `NBLOCKS`.

## Control Flow
The header has no executable control flow. `topaz_pcie.c` uses these constants to drive pre-init handshakes, firmware upload state transitions, flashboot/runtime polling, TX/RX descriptor interpretation, endian detection, and block counting.

## Dependencies
It includes Linux types and local `shm_ipc_defs.h`. Host address macros depend on `BITS_PER_LONG` and intentionally fail compilation for unexpected word sizes.

## Integration Points
Topaz BDA definitions in `topaz_pcie.c` store fields whose values are interpreted through these macros. Register IRQ macros from `topaz_pcie_regs.h` are used to signal state changes or packet events that correspond to these BDA state transitions.

## Risks
This is a firmware ABI boundary. Incorrect state values, descriptor bit masks, endian constants, or block-count calculations can prevent boot or corrupt data transfer. The 32-bit/64-bit host address macros must match how the Topaz endpoint consumes DMA addresses; this implementation uses a 32-bit DMA mask.

## Test/Build Signals
Compile on expected word-size targets to exercise `BITS_PER_LONG` guards. Runtime signals include successful endian detection, pre-init target-ready handshake, firmware block acknowledgements, QLINK-done transition, descriptor length/offset parsing, and no DMA offset error state left uncleared.
