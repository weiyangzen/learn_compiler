# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_seq.c

## Purpose

`aic94xx_seq.c` loads, verifies, downloads, initializes, and starts the AIC94xx central and link sequencers. It is the bridge between the external `aic94xx-seq.fw` firmware image, hardware sequencer RAM, scratch-memory layout, SCB/DDB site initialization, and runtime port-link state in DDB 0.

The file is central to bringing the adapter from reset/configured profile state into a running SAS/SATA controller.

## Important APIs and Data Structures

Public functions are `asd_init_seqs`, `asd_start_seqs`, `asd_release_firmware`, and `asd_update_port_links`.

Important internal functions include sequencer pause/unpause helpers (`asd_pause_cseq`, `asd_unpause_cseq`, `asd_seq_pause_lseq`, `asd_pause_lseq`, `asd_seq_unpause_lseq`), firmware download/verify helpers (`asd_verify_cseq`, `asd_verify_lseq`, `asd_verify_seq`, `asd_download_seq`, `asd_seq_download_seqs`), scratch/CIO initialization helpers (`asd_init_cseq_mip`, `asd_init_cseq_mdp`, `asd_init_lseq_mip`, `asd_init_lseq_mdp`, `asd_init_scb_sites`, `asd_init_cseq_cio`, `asd_init_lseq_cio`), and DDB helpers (`asd_init_ddb_0`, `asd_seq_init_ddb_sites`).

The main firmware metadata structure is `struct sequencer_file_header` from `aic94xx_seq.h`. File-scope firmware state includes `sequencer_fw`, CSEQ/LSEQ interrupt vectors, idle-loop addresses, mode-2 task address, code pointers/sizes, and computed `first_scb_site_no`/`last_scb_site_no`.

## Control Flow

`asd_init_seqs` requests firmware through `asd_request_firmware`, validates checksum, vector table sizes, and major version, extracts CSEQ/LSEQ code and interrupt vectors, downloads the code, and initializes sequencer memory/register state.

Download uses `asd_seq_download_seqs`: CSEQ is downloaded first, then all enabled LSEQs are downloaded together, falling back to per-LSEQ download if the bulk path fails. The DMA download path pauses all sequencers, disables/clears interrupts, allocates coherent overlay memory, writes `OVLYDMAADR`, `OVLYDMACNT`, and `OVLYDMACTL`, waits for DMA completion, restores interrupt enables, and verifies programmed RAM.

`asd_seq_setup_seqs` clears DDB sites, initializes SCB sites and free-list links, initializes CSEQ scratch pages, initializes LSEQ scratch pages for enabled PHYs, programs CSEQ CIO registers and interrupt vectors, initializes reserved DDB 0 shared state, initializes LSEQ CIO registers, and clears CSEQ post-init interrupt state.

`asd_start_seqs` resets the CSEQ and LSEQ program counters to firmware idle loops and unpauses the central sequencer followed by each enabled link sequencer.

`asd_update_port_links` updates DDB 0 `port_map_by_links` and `phy_is_up` for a formed port, retrying atomic byte updates under the DDB lock.

## Dependencies

This file depends on `aic94xx_reg.h`, `aic94xx_hwi.h`, `aic94xx_seq.h`, and `aic94xx_dump.h`. It uses firmware-class APIs (`request_firmware`, `release_firmware`, `MODULE_FIRMWARE`), PCI device names, DMA coherent allocation, MMIO accessors, SCB/DDB site accessors, and hardware profile data from `asd_ha->hw_prof`.

It also depends on `aic94xx_reg_def.h` register and scratch offsets through `aic94xx_reg.h`, and on `aic94xx_sas.h` structures such as `struct scb_header`, `struct asd_ddb_seq_shared`, and DDB/SCB sizes.

## Integration Points

Probe/init code must call `asd_init_seqs` after hardware profile discovery and before the adapter can process SCBs. It must call `asd_start_seqs` after interrupts and queues are ready. Cleanup paths call `asd_release_firmware`.

`aic94xx_scb.c` calls `asd_update_port_links` after identifying attached devices and forming ports. Task and TMF posting paths depend on the SCB sites, done-list base pointers, DDB 0 state, queue heads, and firmware code initialized here.

## Risks

Firmware validation checks checksum, vector counts, and major version, but code offsets and sizes are trusted after header conversion. A malformed firmware file could cause out-of-bounds pointer selection if not constrained by firmware-loader guarantees elsewhere.

Sequencer initialization order is fragile: SCB sites must be initialized before scratch pages because scratch state uses computed first/last site values; DDB 0 must be initialized before port-link updates; sequencers must stay paused during RAM download and scratch setup.

Global file-scope firmware state means multiple adapters share one loaded firmware image and vector/code pointers. Lifetime must match all adapters using it.

`asd_update_port_links` retries DDB byte updates and reports parity errors, but failure leaves firmware with stale port mapping or `phy_is_up` state.

## Test and Build Signals

Build signals include successful resolution of firmware APIs, register macros, SCB/DDB site helpers, and packed firmware header fields.

Runtime signals include firmware request success for `aic94xx-seq.fw`, checksum and major-version acceptance, CSEQ and LSEQ download verification, no enabled-PHY failure, initialized SCB/DDB counts, successful CSEQ/LSEQ unpause, and functioning task completions. Port hotplug should update DDB 0 without parity errors.
