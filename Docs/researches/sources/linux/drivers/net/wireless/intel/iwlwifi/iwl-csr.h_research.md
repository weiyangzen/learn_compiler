# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-csr.h

## Purpose
This header defines iwlwifi Control and Status Register addresses, bit masks, hardware revision extraction helpers, interrupt causes, mailbox bits, CSR/HBUS/SHR access addresses, MSI-X causes, and hardware MAC address register offsets.

## Important APIs/Data Structures
The file is macro-heavy. Important register groups are CSR base registers (`CSR_HW_IF_CONFIG_REG`, `CSR_INT`, `CSR_INT_MASK`, `CSR_RESET`, `CSR_GP_CNTRL`, `CSR_HW_REV`, `CSR_HW_RF_ID`), EEPROM/OTP registers, LTR registers, IPC sleep/reset registers, interrupt masks, GPIO/reset/GP control bits, ucode-driver mailbox bits, HBUS target memory/periphery registers, and MSI-X cause registers.

Important extraction helpers include `CSR_HW_REV_TYPE`, `CSR_HW_REV_STEP_DASH`, `CSR_HW_RFID_TYPE`, `CSR_HW_RFID_STEP`, `CSR_HW_RFID_IS_CDB`, and `CSR_ADDR_BASE`. Silicon step constants are defined in an anonymous enum.

## Control Flow
The header has no runtime control flow. It encodes how transport code should read/write registers: CSR registers are accessible through simple PCI bus access, HBUS internal resources require NIC access, and SHR registers use indirect PCI access without powering the MAC.

## Dependencies
It depends on bit macros and on transport/config structures for macros that take `trans`, such as `CSR_ADDR_BASE`. It is included by configuration, driver, and transport code that performs PCI register access.

## Integration Points
Transport initialization, interrupt handling, reset, RF-kill, EEPROM/OTP reads, hardware revision detection, firmware filename selection, MSI-X routing, and MAC address extraction all use these constants. `iwl-drv.c` uses HW/RF revision helpers while constructing firmware prefixes and checking unsupported steps.

## Risks
Register offsets and masks are hardware ABI. Mixing CSR and HBUS access methods can fail when the MAC is asleep. Interrupt masks are shared between legacy and MSI-X flows. HW/RF type extraction feeds firmware selection, so bitfield mistakes can prevent device startup.

## Test/Build Signals
Build signals include all PCIe transport and driver users. Runtime validation should check interrupt acknowledgement/masking, reset flow bits, RF-kill mailbox behavior, EEPROM/OTP access, hardware and RF revision parsing for known devices, MSI-X cause decoding, and MAC address register reads.
