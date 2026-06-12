# Research: sources/linux/drivers/media/pci/bt8xx/dst.c

## Purpose
TwinHan DST DVB frontend/card driver for bt878-based boards, handling GPIO-mediated ASIC control, I2C command exchange, device identification, tuning for DVB-S/T/C/ATSC, DiSEqC/tone/voltage control, signal reporting, and DVB frontend attachment.

## Important APIs/Data Structures
Module parameters `verbose`, `dst_addons`, and `dst_algo` control logging, CA daughterboard behavior, and frontend tuning algorithm selection. Exported APIs include `rdc_reset_state()`, `dst_pio_disable()`, `dst_wait_dst_ready()`, `dst_error_recovery()`, `dst_error_bailout()`, `dst_comm_init()`, `write_dst()`, `read_dst()`, `dst_check_sum()`, and `dst_attach()`. Static tables `tuner_list[]` and `dst_tlist[]` map firmware/device strings to tuner and capability flags. `struct dst_state` from `dst_common.h` holds command buffers, decoded frontend state, feature flags, and the embedded `dvb_frontend`.

## Control Flow
Low-level GPIO helpers use `bt878_device_control()` to enable, write, read, reset, and set TS packet size. `dst_comm_init()` enables PIO and resets the RDC state machine; `write_dst()`/`read_dst()` perform I2C transfers with retry and recovery. `dst_probe()` initializes the ASIC, reads the device ID, identifies model/tuner/capabilities, optionally reads MAC/firmware/card/vendor data, and sets TS188/TS204 packet size. Tuning converts DVB property cache values into `tx_tuna` command bytes, writes them to hardware, reads tune status back into `decode_*` fields, and exposes status/strength/SNR. `dst_attach()` probes, selects frontend ops by DST type, and returns the initialized state.

## Dependencies
Depends on Linux DVB frontend core, I2C transfers, delays, 64-bit division, bt878 GPIO control from `dst_priv.h`, constants/state from `dst_common.h`, and optional CA attachment teardown through `dst_ca_attach()` state.

## Integration Points
Called by bt8xx DVB support to attach a `dvb_frontend` to a bt878 transport device. Frontend ops integrate with the DVB core for `set_frontend`, `tune`, `get_frontend`, signal reads, DiSEqC, voltage, tone, and release. The CA driver reuses exported communication and reset helpers.

## Risks
The protocol is timing-sensitive, with many fixed sleeps, ACK checks, and firmware-specific packet layouts. Device detection falls back to satellite/symdiv defaults on unknown IDs, which may misconfigure hardware. Several capabilities are inferred from short firmware strings and magic bytes. The file includes duplicated source fragments in the shown code (for example repeated assignments/returns), which are build-risk markers. Error recovery toggles GPIO reset/PIO and can disrupt concurrent CA or tune commands if locking boundaries change.

## Test/Build Signals
Build requires DVB frontend, I2C, bt878 control definitions, and dst common headers. Runtime signals include recognized device model logs, correct frontend type/name, successful tune operations for each supported delivery system, stable `read_status` lock reporting, valid signal/SNR reads after tune, working DiSEqC/voltage/tone on satellite boards, and clean release including CA unregister when present.
