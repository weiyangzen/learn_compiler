# Research: sources/linux/drivers/char/xilinx_hwicap/xilinx_hwicap.c

## Purpose
Provides the user-facing Xilinx HWICAP character driver. It owns device discovery, char-device registration, open/read/write semantics, FPGA family register maps, and backend selection between buffer-based and FIFO-based ICAP transports.

## Important APIs/Data Structures
- `struct hwicap_drvdata`: per-device frontend state shared with both backends.
- `struct hwicap_driver_config`: function-pointer table used to abstract backend differences.
- FPGA family register maps `v2_config_registers`, `v4_config_registers`, `v5_config_registers`, and `v6_config_registers`.
- Core lifecycle helpers: `hwicap_initialize_hwicap()`, `hwicap_command_desync()`, `hwicap_get_configuration_register()`, `hwicap_setup()`, `hwicap_drv_probe()`, and `hwicap_drv_remove()`.
- File operations: `hwicap_open()`, `hwicap_read()`, `hwicap_write()`, and `hwicap_release()`.

## Control Flow
Module init registers the class, reserves the major/minor range, and registers a platform driver keyed by device-tree compatibles. Probe picks a backend from match data, chooses an FPGA family register map from `xlnx,family`, allocates `hwicap_drvdata`, maps MMIO resources, adds the cdev, and creates `/dev/icapN`. Open serializes on global and per-device mutexes, rejects concurrent opens, and performs an initialization sequence: reset, DESYNC, read IDCODE via crafted packets, then DESYNC again. Writes buffer userspace bytes until they form complete 32-bit words, pass those words to the selected backend, and preserve up to three tail bytes between calls. Reads similarly operate on complete words, caching leftover bytes for subsequent reads. Release flushes any partial write word with zero padding, sends DESYNC, and clears the open flag. Remove destroys the device node, cdev, and probed-device slot.

## Dependencies
- Platform-device and device-tree infrastructure.
- The two backend implementations and shared constants from `xilinx_hwicap.h`.
- Character-device, MMIO, mutex, and userspace copy helpers.

## Integration Points
This is the integration hub for the HWICAP subsystem: it translates userspace byte streams into backend word transactions, chooses the backend via DT match data, and chooses the configuration-register numbering scheme via the FPGA family string. It also exposes the `/dev/icap*` ABI under the `xilinx_config` device class.

## Risks
The ABI is word-oriented but the file interface is byte-oriented, so the read/write leftover logic is subtle and easy to regress. Error handling in `hwicap_write()` collapses backend failures into `-EFAULT`, which blurs transport errors. The driver supports only one device slot, tracks that slot manually, and assumes userspace understands the ICAP synchronization protocol well enough to avoid leaving hardware wedged.

## Test/Build Signals
Build signals are clean platform-driver registration and linkage against both backend configs. Runtime signals include successful device-node creation, a working open initialization sequence, correct behavior for partial-byte reads/writes across call boundaries, and proper cleanup on close/remove. Device-tree compatible selection and family-string mapping are key bring-up checks.
