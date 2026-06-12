# Research: sources/linux/drivers/infiniband/hw/hfi1/firmware.c

## Purpose

`firmware.c` handles HFI1 firmware acquisition, validation, download, hardware-resource arbitration, firmware-version reporting, and platform-configuration parsing. It covers the 8051 controller firmware, SBus firmware, fabric SerDes firmware, PCIe SerDes firmware, chip resource locking across dual HFI functions, SBus access modes, and extraction of platform tuning fields.

## Important APIs and Data Structures

- Firmware filenames and `MODULE_FIRMWARE()` declarations describe default and alternate blobs for ASIC/RTL, FPGA, fabric, SBus, and PCIe SerDes firmware.
- `struct css_header`, `struct firmware_file`, `struct augmented_firmware_file`, and `struct firmware_details` model authenticated firmware layout, RSA variables, payload pointer, and Linux firmware-core ownership.
- Global `fw_mutex`, `fw_state`, `fw_err`, and the four `firmware_details` objects cache firmware across devices and coordinate retry from default to alternate names.
- Exported/externally used routines include `hfi1_firmware_init()`, `load_firmware()`, `dispose_firmware()`, `load_pcie_firmware()`, `read_8051_data()`, `wait_fm_ready()`, `sbus_request()`, `sbus_request_slow()`, `fabric_serdes_reset()`, `acquire_chip_resource()`, `release_chip_resource()`, `check_chip_resource()`, `init_chip_resources()`, `finish_chip_resources()`, `set_sbus_fast_mode()`, `clear_sbus_fast_mode()`, `parse_platform_config()`, `get_platform_config_field()`, and `read_guid()`.
- `platform_config_cache` fields in `hfi1_devdata` are populated by `parse_platform_config()` and consumed by `get_platform_config_field()`.

## Control Flow

`hfi1_firmware_init()` selects which firmware classes to load based on implementation code, sets default names, and calls `obtain_firmware()`. The first probing device obtains and validates all enabled blobs under `fw_mutex`; later devices reuse the global cache. RTL silicon may retry alternate debug filenames after default acquisition or load failure. `dispose_firmware()` releases cached blobs at module unload.

Firmware validation requests a blob via `request_firmware()`, checks CSS header fields, distinguishes augmented from non-augmented files, extracts modulus/exponent/signature/r2/mu/payload pointers, and rejects non-augmented blobs because the driver cannot generate missing RSA precompute values.

`load_firmware()` first downloads fabric SerDes firmware under the SBus chip resource, then downloads 8051 firmware. SerDes downloads set broadcast groups, turn off SPICOs, stream 32-bit machine-code words through SBus requests, load RSA variables, run the RSA engine, and enable SPICO/interrupts. 8051 download resets the microcontroller memories, loads security variables, writes code RAM through `write_8051()`, marks firmware loaded, runs RSA authorization, releases reset, waits for ready state `0xa0`, reads the firmware version, and writes the host interface version.

SBus resource control uses `acquire_chip_resource()` and `release_chip_resource()` around hardware mutex acquisition and the `ASIC_CFG_SCRATCH` resource bitmap. Dynamic resource bits are scoped per HFI except special I2C handling on discrete devices. `set_sbus_fast_mode()` and `clear_sbus_fast_mode()` switch SBus access modes; `sbus_request_slow()` performs an execute/done handshake with timeout checks.

Platform configuration parsing validates the magic, file length, record headers, table type, table CRC, and metadata version, then caches metadata/data table pointers. `get_platform_config_field()` reads fields by table/index/field metadata, or returns integrated-device scratch-derived values when `config_from_scratch` is set.

## Dependencies

The file uses Linux firmware-core, mutex, delay, CRC32, and CSR access through HFI1 register helpers. It relies on hardware register definitions from included HFI1 headers, device fields in `struct hfi1_devdata`, platform table constants, QSFP/SerDes constants, and logging/debug helpers. It also coordinates with PCIe/link code that requests PCIe firmware and fabric SerDes reset.

## Integration Points

- Probe-time initialization calls `hfi1_firmware_init()` and later `load_firmware()` from device-specific bring-up code.
- PCIe Gen3 transition code calls `load_pcie_firmware()` while holding the SBus resource.
- Link bring-up and reset paths call `fabric_serdes_reset()` to reauthorize/reset fabric SerDes when moving to polling.
- Other modules use `acquire_chip_resource()` for shared chip resources such as SBus, I2C, and QSFP-related access.
- MAD/sysfs/link tuning paths use `get_platform_config_field()` after `parse_platform_config()` populates `dd->pcfg_cache`.

## Risks

- Firmware cache state is global, while load results are device-specific. `FW_TRY`/`FW_FINAL` transitions and retry timing must remain race-free across simultaneous probes.
- Non-augmented firmware is structurally parsed but intentionally rejected; deployments need augmented firmware containing `r2` and `mu`.
- SBus fast mode must be cleared and chip resources released on all load paths; missed cleanup can block the sibling HFI or later operations.
- Hardware mutex acquisition forcibly clears a stuck mutex once before retry; this is useful for recovery but risky if another owner is alive outside this driver.
- Platform config parsing stores pointers into the firmware/config buffer, so buffer lifetime and `cache_valid` must outlive all field reads.
- Several firmware loops interpret payload in 4- or 8-byte chunks and assume validated payload sizing/alignment is compatible with the hardware protocol.

## Test and Build Signals

- Build coverage should catch register constant drift, firmware-core API changes, and platform table enum/limit mismatches.
- Probe logs should show firmware acquisition, download messages, 8051 version, SBus/PCIe/fabric firmware versions, GUID readout, and no RSA timeout/key mismatch warnings on healthy hardware.
- Negative validation signals include missing firmware returning `-ENOENT`, malformed CSS fields returning `-EINVAL`, RSA timeout/auth failure, SBus timeout, platform config CRC failure, and hardware mutex/resource busy failures.
