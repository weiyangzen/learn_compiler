# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/cmd_v2.c

## Purpose
This file implements MIPI I3C HCI v2.0 command descriptor handling. It uses the unified data transfer command format, supports raw CCC handling, and exports `mipi_i3c_hci_cmd_v2`.

## Important APIs/Data Structures
The central descriptor macros are `CMD_U*` for unified transfers and `CMD_A*` for address assignment. `get_i3c_rate_idx()` and `get_i2c_rate_idx()` map configured bus rates to transfer-rate IDs from `xfer_mode_rate.h`. `hci_cmd_v2_prep_private_xfer()` is the common private I3C/I2C descriptor builder.

## Control Flow
Private transfers use the target address directly rather than a DAT index. Small non-read writes of up to five bytes are encoded as immediate data bytes in descriptor words 2 and 3; all other transfers carry a data buffer length. CCC preparation handles raw direct CCCs as private transfers, otherwise it embeds the CCC byte as immediate data byte 0 and conditionally includes it in the IDB count. DAA allocates two descriptors per candidate: one reads the device ID and one assigns the next free dynamic address; successful responses are followed by device registration.

## Dependencies
The implementation depends on `hci.h`, `cmd.h`, `xfer_mode_rate.h`, and the I3C master core. It uses common response helpers from `cmd.h` and does not depend on the v1 DAT helper for normal command targeting.

## Integration Points
`core.c` selects this table when HCI reports the v2 command size. `pio.c` and `dma.c` must write four descriptor words for v2 commands. Extended capability parsing in `ext_caps.c` logs transfer mode/rate tables that correspond to this encoding, though the active selection remains rate-threshold based.

## Risks
The file comments that v2.0 spec support is still in flux. Rate selection is heuristic and only covers SDR/I2C paths used by the current I3C core. Raw CCC behavior changes framing semantics, so vendor quirks from extended capabilities can materially alter command layout.

## Test/Build Signals
Compile coverage should exercise four-word descriptor handling in both PIO and DMA transports. Runtime signals include successful v2 DAA, direct raw CCC transactions on affected vendor hardware, and correct read lengths returned via response descriptors.
