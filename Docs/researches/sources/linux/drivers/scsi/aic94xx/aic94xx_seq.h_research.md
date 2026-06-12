# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_seq.h

## Purpose

`aic94xx_seq.h` defines the public interface and firmware-file header format for AIC94xx sequencer firmware. It names the required firmware file, expected major version, CSEQ/LSEQ vector counts, and exported sequencer lifecycle functions.

The header is the narrow contract between generic driver initialization and the sequencer implementation in `aic94xx_seq.c`.

## Important APIs and Data Structures

Important constants are `CSEQ_NUM_VECS`, `LSEQ_NUM_VECS`, `SAS_RAZOR_SEQUENCER_FW_FILE`, and `SAS_RAZOR_SEQUENCER_FW_MAJOR`.

`struct sequencer_file_header` describes the little-endian firmware image header: checksum, major/minor version, printable version string, offsets and sizes for CSEQ/LSEQ interrupt vector tables, offsets and sizes for CSEQ/LSEQ code blobs, and firmware entry/idle-loop addresses such as `mode2_task`, `cseq_idle_loop`, and `lseq_idle_loop`.

Kernel-visible functions are `asd_init_seqs`, `asd_start_seqs`, `asd_release_firmware`, and `asd_update_port_links`.

## Control Flow

This header has no executable flow. Its structure drives the parsing flow in `aic94xx_seq.c`: request `aic94xx-seq.fw`, read and endian-convert `sequencer_file_header`, validate checksum and vector counts, select code/vector tables by offset, download firmware, initialize sequencer state, and start the sequencers.

The exported function order implied by the API is initialize/download with `asd_init_seqs`, start execution with `asd_start_seqs`, update port-link state as ports form with `asd_update_port_links`, and release firmware storage with `asd_release_firmware` during teardown.

## Dependencies

The header depends on kernel integer types and packed-structure support. Under `__KERNEL__`, it references `struct asd_ha_struct` and `struct asd_phy`, which are defined in the broader aic94xx driver.

It also depends on the external firmware file matching the exact header layout and version expectations.

## Integration Points

`aic94xx_seq.c` implements the API. Other aic94xx initialization and PHY event code include this header to start sequencers and update DDB 0 port mapping.

The `MODULE_FIRMWARE` declaration in the implementation uses `SAS_RAZOR_SEQUENCER_FW_FILE`, linking the driver to userspace firmware installation.

## Risks

The firmware header uses raw offsets and sizes into a byte blob. If producer and consumer disagree on packing, endianness, or vector counts, firmware download can fail or program invalid code.

Only the major version is fixed by `SAS_RAZOR_SEQUENCER_FW_MAJOR`; minor-version behavior must remain backward-compatible.

## Test and Build Signals

Build signals include successful inclusion from sequencer and SCB code, and matching prototypes for sequencer lifecycle functions.

Runtime signals include loading `aic94xx-seq.fw`, printing the firmware version, accepting major version 1, validating vector table sizes of 3 and 11, and successfully starting all enabled sequencers.
