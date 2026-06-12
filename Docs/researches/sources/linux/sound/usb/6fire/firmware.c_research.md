# Research: sources/linux/sound/usb/6fire/firmware.c

## Purpose
Loads and validates TerraTec DMX 6Fire USB firmware stages: EZ-USB loader firmware, FPGA bitstream, and application firmware.

## Important APIs/data structures
Exports `usb6fire_fw_init`. Declares firmware names with `MODULE_FIRMWARE`, known firmware versions, endpoint max-packet table, and `struct ihex_record` for Intel HEX parsing.

## Control flow
`usb6fire_fw_init` reads device firmware state via vendor control transfer. State `0x01` uploads loader IHX and asks for reconnect/reprobe, state `0x02` validates version, uploads FPGA bin with bit-reversal, writes endpoint packet-size data, then uploads app IHX, and state `0x03` validates ready firmware. IHX upload stops the EZ-USB CPU, writes records, optional postdata, then resumes it.

## Dependencies
Uses Linux firmware loader, USB control/bulk messages, `hex_to_bin`, `bitrev8`, and local firmware/chip headers.

## Integration points
`chip.c` calls this before ALSA card creation. `ep_w_max_packet_size` must stay synchronized with PCM packet-size tables and firmware expectations.

## Risks
Firmware availability is mandatory after cold start. IHX parser accepts only data and EOF records. Any endpoint packet-size mismatch can break isochronous PCM. `FW_NOT_READY` means the probe intentionally exits without registering a card.

## Test/build signals
Build signal is firmware declarations and `FW_LOADER/BITREVERSE` selection. Runtime signals are successful request of all three firmware files, valid version bytes, and a second probe reaching `FW_READY`.
