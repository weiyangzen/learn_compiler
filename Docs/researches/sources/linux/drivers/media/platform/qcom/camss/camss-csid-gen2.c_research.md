# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-gen2.c

## Purpose

This file implements generic second-generation Qualcomm CAMSS CSID hardware operations. It supports CSI2 RX/RDI programming, gen2 test-pattern generator setup, reset/IRQ handling, lite offset differences, and exposes `csid_ops_gen2`.

## Important APIs/Data Structures

- Register macros describe top IRQs, CSI2 RX config, RDI config/control/drop/subsample registers, and TPG registers.
- `__csid_configure_rx()` writes active lanes, lane assignment, PHY ID, ECC, VC mode, MISR, and clock-gating values.
- `__csid_configure_testgen()` programs test-generator VC, blanking, seed, frame size, data type, payload mode, encode format, and lane count.
- `__csid_configure_rdi_stream()` programs per-VC RDI data type, VC, DT ID, payload decode mode, timestamping, drop/subsample defaults, and enable state.
- `csid_subdev_init()` enables the gen2 test-pattern menu.

## Control Flow

- On stream enable, `csid_configure_stream()` loops over enabled VC bits. For each VC, it configures testgen when enabled, configures RDI, configures CSI2 RX, and resumes RDI at frame boundary.
- On disable, the same path writes disabled state and halts RDI.
- `csid_configure_testgen_pattern()` stores a valid payload mode in `csid->testgen.mode`.
- ISR clears top, CSI2 RX, and each enabled RDI IRQ, then writes the IRQ clear command. Reset-done completes the reset wait.
- Reset clears/masks top reset IRQ, writes reset strobes while preserving registers, and waits for reset completion.

## Dependencies

- Depends on `camss-csid.h`, `camss-csid-gen2.h`, and `camss.h`.
- Uses common format metadata via `csid_get_fmt_entry()`, common output-code selection through `csid_src_pad_code()`, and common lite detection through `csid_is_lite()`.
- Uses MMIO, IRQ, and completion APIs.

## Integration Points

- Built into `qcom-camss.o` and selected by CAMSS resource data for gen2 CSID blocks.
- Common CSID subdev code creates controls and media links; this file handles actual register programming.
- Testgen can replace the external CSIPHY input when the common link logic allows it.

## Risks

- Lite versus full register offsets are embedded in macros; wrong resource metadata will address wrong blocks.
- The TPG uses source-pad formats indexed by enabled VC, so format propagation must happen before enabling test patterns.
- Reset completion is IRQ-driven and can fail if top IRQ masks or clear commands are sequenced incorrectly.

## Test/Build Signals

- Build should compile `camss-csid-gen2.o` and resolve `csid_ops_gen2`.
- Runtime tests should include live sensor input, test pattern modes, multiple VC/RDI streams, reset timeout behavior, and lite/full CSID variants.
