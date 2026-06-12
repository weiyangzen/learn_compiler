# Research: sources/linux/drivers/comedi/drivers/icp_multi.c

## Purpose
This file implements the Comedi PCI driver for the Inova ICP_MULTI board. It supports immediate analog input/output and digital input/output, while explicitly leaving interrupt, counter, and DMA support unimplemented.

## Important APIs/data structures
- Register macros describe the MMIO control/status map for ADC, DAC, DIO, interrupt, and counter blocks.
- `icp_multi_ai_insn_read()` and `icp_multi_ao_insn_write()` implement synchronous AI/AO transactions.
- `icp_multi_reset()` disables interrupts, zeroes AO channels, and clears digital outputs during attach.
- `range_codes_analog[]` maps Comedi range indices to board programming bits.

## Control flow
`icp_multi_auto_attach()` enables the PCI function, remaps BAR2, allocates four subdevices, and calls `icp_multi_reset()` before publishing the device.

AI reads build an ADC control word from channel, range, and reference type, write it to the ADC CSR, then for each sample set the start bit, wait for `icp_multi_ai_eoc()` to report conversion completion, and read the 12-bit sample from the AI register. AO writes select channel/range, poll `icp_multi_ao_ready()`, write the new value, and pulse the DAC start bit. DI reads are direct MMIO reads; DO writes mirror Comedi state into the output register.

## Dependencies
- Linux PCI MMIO and small delay support.
- Comedi PCI helpers and timeout helpers.
- Board-specific register map defined locally.

## Integration points
- Registered via `module_comedi_pci_driver()`.
- Exposes four subdevices: `AI`, `AO`, `DI`, and `DO`.
- Uses Comedi readback allocation for AO state tracking.

## Risks
- The file header explicitly states interrupts, counters, and DMA are not supported.
- `icp_multi_reset()` hard-resets AO outputs to zero on attach, which is operationally significant.
- AI and AO rely on short busy-bit polling loops with no fallback recovery beyond timeout failure.
- Although the board has 16 DI channels, only 8 DO channels are exposed.

## Test/build signals
- Header status is `works`.
- The driver is straightforward and self-contained, with one PCI ID and no firmware dependency.
- No dedicated tests are present; expected confidence comes from the relatively simple synchronous code path.
