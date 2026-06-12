# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_masks.h

## Purpose
This header supplies the bitfield layout for the Goya PCI north-router register block. It does not define addresses; instead it explains how software packs and unpacks credit limits, debug arbitration state, split-transaction controls, address-range filters, regulator enables, and scrambling flags once the companion register addresses are known.

## Important APIs/Data Structures
The usable API is the macro set itself: `PCI_NRTR_*_SHIFT` and `PCI_NRTR_*_MASK`. The main data groupings are HBW/LBW max-credit fields, per-direction debug arbiter selectors, split-transaction knobs such as `SPLIT_CFG`, timeout and saturation fields, HBW/LBW range match encodings, `RGLTR` enable/result bits, and the `SCRAMB_EN` and `NON_LIN_SCRAMB` single-bit controls.

## Control Flow
There is no executable flow in the file, but the implied programming sequence is clear. Software would read or compose a 32-bit register value, use the shift/mask pair for the target field, then write the encoded result through MMIO. Credit and split-control fields would typically be programmed before traffic starts, while debug, hit, and result fields are read back after traffic or diagnostics run.

## Dependencies
This file depends on the paired address map in `pci_nrtr_regs.h`; without those `mmPCI_NRTR_*` definitions the masks are not actionable. It also depends on generic MMIO helpers elsewhere in the driver stack that know how to read and write Goya registers.

## Integration Points
The mask names mirror the register names in the companion `_regs.h` file, so driver code can bind an address macro to the matching field macros with minimal ambiguity. The repeated HBW/LBW and per-port arbitration fields suggest integration with PCI ingress routing setup, congestion tuning, debug dump code, and address-decoding initialization paths.

## Risks
The main risk is field misuse: several registers pack multiple independent values, and writing an unmasked literal could silently corrupt adjacent controls. The range-base and range-mask fields are also easy to misprogram because HBW uses split high/low address pieces while LBW uses narrower single-word encodings. Debug-related fields look readable but may be mistaken for writable policy controls if the caller does not check the hardware contract.

## Test/Build Signals
Build-time signal is limited to successful macro expansion in any code that includes the file. Runtime signal would come from register readback matching expected masks, stable credit behavior, expected range-hit indicators, and regulator/scrambler result registers responding after configuration.
