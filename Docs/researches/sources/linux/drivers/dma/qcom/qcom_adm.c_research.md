# Research: sources/linux/drivers/dma/qcom/qcom_adm.c

## Purpose
This file implements Qualcomm's ADM DMAengine driver for slave peripherals. It programs command-pointer lists for the ADM hardware, supports both flow-controlled and non-flow-controlled scatter-gather transfers, handles per-channel interrupts, and registers an OF DMA controller.

## Important APIs/Data Structures
- `struct adm_device` is the controller object holding MMIO base, DMAengine device, clock/reset handles, execution environment id, channels array, and IRQ.
- `struct adm_chan` wraps one `virt_dma_chan`, slave configuration, CRCI/mux settings, current descriptor pointer, and error state.
- `struct adm_async_desc` stores one queued transfer's total length, DMA-mapped command list memory, CRCI configuration, and a `virt_dma_desc`.
- Hardware descriptor formats are `struct adm_desc_hw_box` for flow-controlled row/box transfers and `struct adm_desc_hw_single` for simple linear moves.
- Key entry points are `adm_prep_slave_sg()`, `adm_slave_config()`, `adm_issue_pending()`, `adm_tx_status()`, `adm_terminate_all()`, `adm_dma_probe()`, and `adm_dma_xlate()`.

## Control Flow
- `adm_dma_probe()` maps registers, reads the `qcom,ee` property, enables clocks, toggles resets, allocates 16 channels, resets CRCI lines, programs client interfaces and low-power control, requests the IRQ, registers the DMAengine device, and exposes it through OF DMA translation.
- Client binding goes through `adm_dma_xlate()`, which matches the requested channel id and optionally records a per-client CRCI value from the phandle arguments.
- `adm_slave_config()` copies the caller's `dma_slave_config` and captures any Qualcomm peripheral configuration extension carrying a CRCI.
- `adm_prep_slave_sg()` validates direction and flow-control parameters, counts required hardware descriptors, allocates a command list buffer, fills it using `adm_process_fc_descriptors()` or `adm_process_non_fc_descriptors()`, DMA-maps it, creates the command-pointer list entry, and returns a prepared virtual descriptor.
- `adm_issue_pending()` starts work if no descriptor is active; `adm_start_dma()` programs channel configuration once, optionally sets CRCI block size/mux, and writes the command pointer to hardware.
- `adm_dma_irq()` walks active channel bits in the execution-environment IRQ status register, checks result validity, marks errors on flush/failure, completes the current descriptor, and immediately starts the next one if queued.
- `adm_terminate_all()` flushes the channel in hardware and frees queued descriptors.

## Dependencies
- Depends on DMAengine core, `virt-dma`, OF DMA controller support, DMA mapping, scatterlist helpers, clocks, resets, and the Qualcomm peripheral config extension in `linux/dma/qcom_adm.h`.
- Requires DT wiring for `qcom,ee`, IRQ, clocks, and reset controls.
- Uses hardware-specific CRCI and client-interface register programming embedded directly in this file.

## Integration Points
- Exposes `DMA_SLAVE` and `DMA_PRIVATE` capabilities to Linux DMAengine clients.
- Device-tree DMA clients can request a channel and optional CRCI number through the phandle arguments handled by `adm_dma_xlate()`.
- Integrates tightly with Qualcomm peripheral flow-control semantics, especially when `device_fc` is enabled in the slave configuration.

## Risks
- Descriptor generation is complex: flow-controlled transfers split into box and single commands based on burst size, remainder, and maximum row count, making off-by-one or length bugs high-impact.
- Residue reporting is coarse; queued descriptors report full length and in-progress descriptors report zero residue, so clients cannot expect precise mid-transfer progress.
- Probe has a long hardware bring-up chain across clocks, resets, and static CI programming, so platform misconfiguration causes early hard failures.
- Error handling is channel-local but minimal: once `achan->error` is set, status degrades to `DMA_ERROR` without richer recovery.

## Test/Build Signals
- Build signal: compiled as `module_platform_driver(adm_dma_driver)` and matched by the `qcom,adm` compatible string.
- Runtime signal: successful probe requires clocks, reset controls, MMIO, IRQ, and `qcom,ee`; success also depends on DMAengine registration and OF DMA controller registration.
- Functional signals include correct IRQ delivery, DMA mapping of command lists, and channel results with `ADM_CH_RSLT_VALID` set on completion.

