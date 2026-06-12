# Research: sources/linux/drivers/media/pci/bt8xx/dst_ca.c

## Purpose
Implements the DVB CA device for DST common-interface capable cards, translating Linux DVB CA ioctls and EN50221-style tags into DST CI command packets sent through the DST ASIC communication path.

## Important APIs/Data Structures
Main exported entry is `dst_ca_attach()`, which registers a `DVB_DEVICE_CA`. `dst_ca_fops` provides open/release/read/write/ioctl methods, with ioctl dispatch in `dst_ca_ioctl()`. Helpers include `dst_ci_command()`, `dst_put_ci()`, `ca_get_app_info()`, `ca_get_ca_info()`, `ca_get_slot_info()`, `ca_get_slot_caps()`, `ca_send_message()`, `ca_get_message()`, `ca_set_pmt()`, and `asn_1_decode()`. Uses `struct dst_state.messages` as the shared message buffer.

## Control Flow
CA ioctls allocate temporary CA structures, lock `dst_ca_mutex`, resolve the `dst_state`, and dispatch by command. Send-message parses the first three bytes as a CA tag and handles CA PMT, CA PMT reply, app-info enquiry, and CA-info enquiry. CI commands acquire `state->dst_mutex`, initialize DST communication, write command bytes, disable PIO, read ACK, optionally wait for readiness, and read up to 128 reply bytes. Attach registers a DVB CA device and stores the returned handle in `dst->dst_ca`.

## Dependencies
Depends on DVB CA UAPI structs, `media/dvbdev.h`, DVB frontend types, `dst_ca.h` tag constants, and communication/reset/checksum helpers from `dst_common.h`/`dst.c`.

## Integration Points
`dst.c` release unregisters `state->dst_ca` and may symbol-put the attach hook under media attach. Userspace accesses this file through the DVB CA character device and ioctls such as `CA_SEND_MSG`, `CA_GET_MSG`, `CA_RESET`, `CA_GET_SLOT_INFO`, and `CA_GET_CAP`.

## Risks
The code handles fixed-size hardware buffers and partially validates returned lengths; malformed CAM replies can still stress message transformations. Several operations are marked not implemented or provisional, such as descrambler description and CA PMT reply processing. The shown source contains duplicated `kfree(hw_buffer)` and an extra brace in the slot capability path, both important build/runtime risk signals. Global `dst_ca_mutex` serializes all CA devices, while `state->dst_mutex` serializes hardware access; changing either can expose command interleaving.

## Test/Build Signals
Build requires DVB core CA support and the DST common communication symbols. Runtime signals include successful `dvb_register_device()` for a CA node, `CA_GET_SLOT_INFO` reflecting module present/ready bits, `CA_GET_CAP` returning one CI slot, app/CA info enquiries filling `state->messages`, CA PMT writes receiving ACK, and clean unregister during frontend release.
