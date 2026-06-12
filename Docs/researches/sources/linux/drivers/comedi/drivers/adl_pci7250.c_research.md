# Research: sources/linux/drivers/comedi/drivers/adl_pci7250.c

## Purpose
This file drives the ADLINK PCI-7250, LPCI-7250, and LPCIe-7250 relay-output plus isolated-digital-input boards. It supports both older port-I/O variants and newer MMIO variants.

## Important APIs/Data Structures
- Access helpers `adl_pci7250_read8()` and `adl_pci7250_write8()` abstract MMIO versus port I/O.
- `adl_pci7250_do_insn_bits()` and `adl_pci7250_di_insn_bits()`: byte-sliced DO/DI operations over up to 32 channels.
- `pci7250_auto_attach()`: detects resource style, channel count, and subdevice layout.
- PCI ID table distinguishes the newer MMIO-only LPCIe-7250 variant by subsystem device `0x7000`.

## Control Flow
Attach enables PCI resources, verifies BAR2 length, chooses MMIO or I/O-port access from BAR flags, and determines whether the board should expose 8 or 32 channels. Newer LPCIe-7250 boards are capped at 8 channels because they cannot host expansion modules; older boards are treated as if up to three PCI-7251 modules may be present, yielding 32 inputs and 32 relay outputs. The driver allocates two subdevices: DO and DI. DO writes update `s->state` through `comedi_dio_update_state()`, then iterate byte-wide relay registers at even offsets. DI reads iterate odd-offset input registers and pack their bytes into one return word. Attach also seeds relay software state by reading the even-offset output registers.

## Dependencies
- Comedi PCI helper APIs.
- Generic DIO state helper.
- Optional `CONFIG_HAS_IOPORT` support for non-MMIO boards.

## Integration Points
This driver is a good example of one implementation serving both MMIO and port-I/O hardware variants while preserving the same Comedi userspace contract. It plugs into the standard PCI auto-config path with no async or interrupt behavior.

## Risks
- The 32-channel assumption on older boards is intentionally optimistic; absent expansion modules merely leave some channels nonfunctional.
- Support for port-I/O variants disappears when the kernel lacks `CONFIG_HAS_IOPORT`.
- Output and input registers are interleaved at even/odd offsets, so any addressing error flips DI/DO semantics.

## Test/Build Signals
- The source comments capture a recent 2025 maintenance update and explicit variant handling, suggesting active upkeep.
- Hardware validation should check both subsystem-device branches: 8-channel newer LPCIe boards and 32-channel legacy-capable boards.
- Successful attach creates exactly two subdevices with identical channel counts.
