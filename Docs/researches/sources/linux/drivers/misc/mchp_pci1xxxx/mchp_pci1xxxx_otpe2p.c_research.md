# Research: sources/linux/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_otpe2p.c

## Purpose
This auxiliary driver exposes PCI1XXXX OTP and EEPROM storage through the nvmem subsystem.

## Important APIs/Data Structures
`struct pci1xxxx_otp_eeprom_device` holds the auxiliary device, MMIO base, two `nvmem_config` structures, and registered nvmem devices. Constants define an 8 KiB EEPROM, 8 KiB OTP, PF3 system register window, EEPROM command/data registers, OTP command/status registers, polling timeouts, and system lock bits.

## Control Flow
Probe maps the PF3 system register region, takes the system lock, powers up OTP, optionally registers EEPROM if `is_eeprom_responsive()` succeeds, releases the lock, and always registers OTP. EEPROM read/write loops operate byte by byte through command/data registers and poll the busy bit. OTP read/write sets an address, programs read or byte-program mode, triggers GO, polls busy, and checks pass/fail. Remove takes the lock and powers down OTP.

## Dependencies
It depends on auxiliary bus, MMIO accessors, `read_poll_timeout()`, and nvmem provider APIs. It consumes the parent-provided MMIO start from `gp_aux_data_type`.

## Integration Points
It binds to `mchp_pci1xxxx_gp.gp_otp_e2p`. Users interact through nvmem sysfs or nvmem consumers using names `pci1xxxx_eeprom` and `pci1xxxx_otp`.

## Risks
OTP programming is irreversible at the hardware level. The driver serializes hardware access with a system lock register, but there is no explicit kernel mutex around concurrent nvmem operations. Timeout handling maps hardware/software timeout to `-EIO`.

## Test/Build Signals
Probe success creates the OTP nvmem device and, when responsive, the EEPROM nvmem device. Read/write tests should verify bounds clipping, timeout errors, and OTP power-down on remove.
