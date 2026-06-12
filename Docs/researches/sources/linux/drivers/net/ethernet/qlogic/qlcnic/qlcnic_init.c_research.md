# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_init.c

## Purpose

`qlcnic_init.c` provides initialization and firmware-loading support for qlcnic adapters. It allocates and frees software receive resources, releases DMA-backed RX/TX buffers, reads flash/ROM contents, initializes CRB hardware state from ROM tables, validates firmware images, loads firmware into device memory, checks PEG readiness/heartbeat, determines reset need, and manages the optional request-firmware path.

## Important APIs and Data Structures

- Buffer/resource APIs include `qlcnic_release_rx_buffers()`, `qlcnic_reset_rx_buffers_list()`, `qlcnic_release_tx_buffers()`, `qlcnic_free_sw_resources()`, and `qlcnic_alloc_sw_resources()`.
- ROM/flash APIs include `qlcnic_rom_fast_read_words()`, `qlcnic_rom_fast_read()`, `qlcnic_pinit_from_rom()`, and the internal `do_rom_fast_read()`/`do_rom_fast_read_words()` helpers.
- Firmware state APIs include `qlcnic_check_fw_status()`, `qlcnic_setup_idc_param()`, `qlcnic_check_flash_fw_ver()`, `qlcnic_need_fw_reset()`, `qlcnic_load_firmware()`, `qlcnic_request_firmware()`, and `qlcnic_release_firmware()`.
- Firmware validation helpers operate on `struct uni_table_desc`, `struct uni_data_desc`, `struct qlcnic_flt_header`, and `struct qlcnic_flt_entry` data encoded in flash or firmware files.
- `struct crb_addr_pair` represents a ROM-provided CRB initialization pair, with a target address and data value.
- `crb_addr_xform[]` and `qlcnic_decode_crb_addr()` translate internal Phantom CRB block addresses to external PCI CRB offsets before initialization writes.

## Control Flow

Software resource allocation begins with `qlcnic_alloc_sw_resources()`. It allocates RDS rings for normal and jumbo receive paths, chooses descriptor counts and DMA/SKB sizes from adapter settings and LRO capability, allocates `rx_buf_arr`, initializes free lists and per-buffer reference handles, then initializes SDS ring metadata and TX ring linkage. Error paths call `qlcnic_free_sw_resources()`.

Buffer teardown is split by object type. RX release walks all RDS rings, unmaps each live DMA buffer, and frees its SKB. TX release takes `tx_clean_lock`, unmaps the head DMA mapping and page-fragment mappings recorded in each command buffer, frees any queued SKB, and clears buffer state. `qlcnic_reset_rx_buffers_list()` repopulates free lists after contexts are destroyed.

ROM reads take the ROM lock, program ROMUSB address/count/opcode registers, poll `QLCNIC_ROMUSB_GLB_STATUS` in `qlcnic_wait_rom_done()`, and read `QLCNIC_ROMUSB_ROM_RDATA`. Word reads loop over four-byte chunks and convert to little endian bytes.

`qlcnic_pinit_from_rom()` performs a broad hardware pre-initialization. It clears PEG state, disables I2Q/NIU/timers/MAC blocks, halts PEGs, issues a global reset mask, reads the CRB initialization table from ROM, decodes each CRB address, skips sensitive registers, writes initialization values with special delay handling for global reset, then prepares protocol engines and clears PEG halt status.

Firmware readiness is checked through `qlcnic_cmd_peg_ready()` and `qlcnic_receive_peg_ready()`. `qlcnic_check_fw_status()` waits for both command and receive PEGs, then acknowledges command PEG initialization. Heartbeat checks compare `QLCNIC_PEG_ALIVE_COUNTER` across timed retries.

Firmware validation has two paths. Flash firmware is checked by reading a flash layout entry and comparing its decoded version with `QLCNIC_MIN_FW_VERSION`. File firmware uses `qlcnic_request_firmware()` to try unified image first and then flash image fallback; `qlcnic_validate_firmware()` validates headers, product table selection, bootloader section, firmware section, minimum size, firmware version, and BIOS compatibility before marking `QLCNIC_FW_IMG_VALID`.

Firmware loading copies either requested firmware contents or flash contents into adapter memory using `qlcnic_pci_mem_write_2M()`. It writes bootloader and firmware regions, handles a trailing non-8-byte remainder, delays briefly, starts PEG execution, and updates reset registers.

## Dependencies

This file depends on `qlcnic.h` and `qlcnic_hw.h` for adapter/ring definitions, register constants, firmware structures, mailbox state constants, and hardware memory access helpers. It uses kernel DMA mapping APIs, SKB freeing, `request_firmware()`, `release_firmware()`, `vzalloc`/`vfree`, `kzalloc`, sleeps/delays, and MMIO register access through qlcnic macros. It assumes lock helpers such as `qlcnic_rom_lock()`, `qlcnic_rom_unlock()`, and PCI memory writers are valid for the adapter generation being initialized.

## Integration Points

- `qlcnic_main.c` calls `qlcnic_setup_idc_param()`, firmware start/reset paths, software resource allocation/free paths, and firmware release paths during probe, attach/detach, open/close, suspend/resume, and firmware recovery.
- `qlcnic_hw.c` supplies CRB, ROM-lock, and memory write mechanics used by initialization and firmware load.
- `qlcnic_io.c` consumes the RDS/SDS/TX ring structures initialized here for RX buffer posting, NAPI polling, and TX completion.
- Firmware images named by `QLCNIC_UNIFIED_ROMIMAGE_NAME` and `QLCNIC_FLASH_ROMIMAGE_NAME` are external inputs to `request_firmware()`.

## Risks

- Resource allocation and release must stay symmetric. Missing a DMA unmap or SKB free in error paths can leak memory or leave stale mappings.
- ROM and CRB initialization writes touch low-level device blocks; incorrect skip lists or address translation can reset PCI-visible state or corrupt device memory.
- Firmware validation relies on little-endian structure parsing and bounds checks over untrusted firmware blobs; size or offset mistakes can read outside the firmware image.
- Heartbeat/PEG readiness uses timed polling. Too-short timeouts can fail slow hardware; too-long waits can block probe and recovery.
- `qlcnic_need_fw_reset()` treats existing requested firmware, explicit reset need, and heartbeat failures as reset triggers; incorrect state can cause unnecessary firmware reloads or missed recovery.
- `qlcnic_load_firmware()` writes 64-bit chunks and requires memory writer alignment/range guarantees; firmware layout drift can cause partial loads.

## Test and Build Signals

- Build coverage should catch structure/prototype drift against `qlcnic.h`, `qlcnic_hw.h`, and firmware layout definitions.
- Probe logs should show firmware version checks, firmware loading source, PEG readiness, and board initialization success.
- Runtime validation should include cold probe, warm probe without reset, firmware-file load, flash fallback, firmware-version rejection, and suspend/resume.
- Fault-injection signals include forced `request_firmware()` failure, invalid firmware image sizes/offsets, ROM read timeout, DMA allocation failures, and firmware heartbeat failure.
- Network bring-up after initialization validates that RDS/SDS/TX resource setup is compatible with `qlcnic_io.c` polling and descriptor posting.
