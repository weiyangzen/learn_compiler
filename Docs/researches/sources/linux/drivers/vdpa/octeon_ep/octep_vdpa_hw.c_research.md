# Research: sources/linux/drivers/vdpa/octeon_ep/octep_vdpa_hw.c

## Purpose
This file is the low-level hardware access layer for the Marvell Octeon endpoint vDPA driver. It reads the firmware-emulated virtio PCI capability space, maps the common/device/ISR/notify regions, validates feature support, and provides helpers used by the vDPA operations in `octep_vdpa_main.c`.

## Important APIs/Data Structures
Important exported helpers include `octep_hw_caps_read`, `octep_hw_get_dev_features`, `octep_hw_set_drv_features`, `octep_set_vq_address`, `octep_get_vq_state`, `octep_set_vq_state`, `octep_set_vq_ready`, `octep_get_vq_ready`, `octep_get_vq_size`, and `octep_read_dev_config`. The local mailbox structures `octep_mbox_hdr`, `octep_mbox_sts`, and `octep_mbox` define the device-firmware request/response channel used for virtqueue state migration.

## Control Flow
Initialization starts in `octep_hw_caps_read`: it verifies firmware signatures, walks the emulated PCI capability list, records mapped virtio config areas, reads vendor data for the virtio device id, validates feature bits, allocates per-queue metadata, calculates notify and callback-notify addresses, and initializes the mailbox. Feature reads and writes use selector registers with explicit ACK-bit polling. Queue operations select a queue before touching common config registers. VQ state get/set routes through `octep_process_mbox`, which waits for mailbox availability, writes request data, signals firmware, checks signature/status, and optionally copies response data back.

## Dependencies
The file depends on `octep_vdpa.h`, virtio PCI common config layout, virtio net/crypto config structures, PCI BAR metadata, I/O accessor APIs, `readx_poll_timeout`, and mailbox constants shared with firmware.

## Integration Points
`octep_vdpa_main.c` calls these helpers from its `vdpa_config_ops` implementation. The vDPA core sees only standard vDPA callbacks, while this file translates those callbacks into Octeon BAR reads/writes and firmware mailbox messages.

## Risks
Firmware protocol mismatch can surface as timeouts, invalid signatures, or negative mailbox return codes. Capability parsing assumes the firmware-emulated PCI list is coherent. Queue and feature selectors rely on ACK-bit semantics; broken firmware could leave stale selected state. `octep_verify_features` requires VERSION_1, NOTIFICATION_DATA, and RING_PACKED, so provisioning without those features fails.

## Test/Build Signals
Build is gated by the Octeon vDPA driver configuration and requires virtio PCI definitions. Runtime signals include device logs for mapped capabilities, features, maximum queues, mailbox mapping, and warnings on selector, reset, or mailbox timeouts.
