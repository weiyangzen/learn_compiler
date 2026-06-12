# Research: sources/linux/drivers/soc/qcom/qcom-geni-se.c

## Purpose
This file is the Qualcomm GENI Serial Engine wrapper driver. It manages QUP wrapper resources, provides common serial-engine initialization and transfer-mode helpers to protocol drivers, handles DMA setup/unmapping, manages interconnect votes, and can load protocol firmware into a GENI serial engine.

## Important APIs/data structures
Exported APIs include `geni_se_get_qup_hw_version()`, `geni_se_init()`, `geni_se_select_mode()`, `geni_se_config_packing()`, `geni_se_resources_on()`, `geni_se_resources_off()`, `geni_se_clk_tbl_get()`, `geni_se_clk_freq_match()`, DMA prep/init/unprep helpers, `geni_icc_get()`, `geni_icc_set_bw()`, `geni_icc_set_tag()`, `geni_icc_enable()`, `geni_icc_disable()`, and `geni_load_se_firmware()`.

`struct geni_wrapper` represents the QUP wrapper with base MMIO and wrapper clocks. `struct geni_se_desc` carries compatible-specific clock names. `struct se_fw_hdr` describes a protocol firmware segment inside an ELF firmware file.

## Control flow
The platform probe maps the wrapper MMIO region, gets wrapper clocks for non-ACPI systems, stores the wrapper as driver data, and populates child serial-engine devices. Runtime helpers initialize IO state, clear interrupts, select FIFO/DMA/GPI modes, configure FIFO packing vectors, turn resources and pinctrl states on/off, and prepare DMA descriptors by mapping buffers and programming TX/RX DMA registers.

Clock matching lazily builds a table from `clk_round_rate()` and selects the closest divider-compatible clock for protocol drivers. Interconnect helpers get named paths, set bandwidth, tag paths, and enable or disable them path-by-path.

Firmware loading reads the wrapper `firmware-name` property, chooses FIFO or GPI DMA mode from `qcom,enable-gsi-dma` except UART is forced to FIFO, requests the firmware, locates a matching protocol segment, validates sizes and magic, enables ICC and clocks, writes wrapper/SE clock-gating and configuration registers, copies firmware words into `SE_GENI_CFG_RAMN`, writes firmware revisions, configures transfer mode, and then turns resources and ICC paths back off.

## Dependencies
The driver depends on platform/OF/ACPI infrastructure, clocks, pinctrl PM states, DMA mapping, firmware loading, MMIO accessors, interconnect APIs exposed through `geni_se` structures, and public GENI register/enum definitions from `<linux/soc/qcom/geni-se.h>`.

## Integration points
Child UART/SPI/I2C/I3C protocol drivers use the exported `geni_se` helpers against serial-engine child devices. Device tree compatibles select QUP clock descriptions: `qcom,geni-se-qup`, `qcom,geni-se-i2c-master-hub`, and `qcom,sa8255p-geni-se-qup`. Firmware loading integrates with a wrapper-level `firmware-name` property and per-SE `qcom,enable-gsi-dma`.

## Risks
Firmware parsing mutates odd firmware sizes by rounding `fw_size_in_items` in the header view, so malformed or read-only assumptions should be considered. `geni_find_protocol_fw()` indexes `protocol_name[protocol]` after earlier callers normally validate the protocol; direct misuse could go out of bounds. DMA unprep assumes `se->wrapper` is valid. Resource helpers skip clock/pinctrl handling on ACPI systems. Interconnect enable/disable is not rollback-safe across partially successful path iteration.

## Test/build signals
Build coverage should include GENI SE support and child protocol drivers. Runtime signals include wrapper probe and child population, successful clock acquisition/count validation, protocol drivers reading sane QUP hardware versions, successful FIFO/DMA/GPI mode switching, DMA transfers completing, ICC votes succeeding, and firmware load success for requested protocol segments.
