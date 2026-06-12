# Research: sources/linux/drivers/misc/mei/vsc-fw-loader.c

## Purpose
`vsc-fw-loader.c` initializes Intel Visual Sensing Controller firmware over the VSC transport. It identifies silicon, selects sensor-specific firmware blobs, validates image container structure, downloads bootloader/runtime/config fragments, and boots the camera firmware before MEI VSC operation starts.

## Important APIs/data structures
The exported API is `int vsc_tp_init(struct vsc_tp *tp, struct device *dev)`. Command layouts include `struct vsc_rom_cmd`, `struct vsc_rom_cmd_ack`, and `struct vsc_fw_cmd`. Firmware container structures are `struct vsc_img`, `struct vsc_fw_sign`, `struct vsc_img_frag`, and `struct vsc_fw_loader`. Constants define ROM/FW packet sizes, image magic values, firmware names, image fragment indexes, and command IDs.

## Control flow
`vsc_tp_init()` allocates loader and packet buffers, reads the camera sensor name from ACPI method `SID`, identifies silicon by dumping eFuse and strap addresses through ROM commands, loads the common CSI image and sensor-specific ACE/config images, parses their fragment metadata, downloads the bootloader in ROM packet chunks, then downloads all firmware/config fragments and sends `VSC_CMD_CAM_BOOT`. Firmware references are released after download, including partial-error paths.

## Dependencies
The loader depends on ACPI, firmware loading, bitfield helpers, endian/unaligned helpers, memory sizing helpers, and the VSC transport API in `vsc-tp.h`. Firmware files are expected under `intel/vsc/`, including `ivsc_fw.bin`, `ivsc_pkg_<sensor>_0.bin`, and `ivsc_skucfg_<sensor>_0_1.bin`.

## Integration points
`platform-vsc.c` calls `vsc_tp_init()` from its hardware reset path when interrupts are enabled. Transfers use `vsc_tp_rom_xfer()`, so this loader operates before normal packetized VSC runtime commands are available.

## Risks
The loader trusts firmware container offsets after validation of magic, counts, and basic bounds; malformed images can fail initialization. It uses a simple additive CRC required by the device protocol, not a security check. Missing ACPI `SID`, unsupported stepping, absent firmware files, or inconsistent image sizes abort VSC startup.

## Test/build signals
Build requires firmware loader and VSC transport symbols. Runtime signals include ACPI `SID` success, firmware files present in the expected paths, successful silicon stepping logs, bootloader download completion, firmware download completion, and subsequent MEI VSC startup.
