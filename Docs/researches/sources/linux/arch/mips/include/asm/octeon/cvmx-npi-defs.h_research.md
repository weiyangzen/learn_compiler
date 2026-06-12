# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-npi-defs.h

## Purpose
This header defines the older Octeon NPI register interface, covering packet input/output queues, dual-priority DMA, PCI-side configuration space shadows, interrupt aggregation, and memory access windows. It is a hardware description layer used by code that initializes and services the original NPI/PCI host path.

## Important APIs/data structures
- `#define CVMX_NPI_*`: CSR address macros for queue base addresses, buffer sizes, DMA, input/output control, interrupts, BAR1 entries, PCI config/status windows, port instruction headers, and timeout control.
- `union cvmx_npi_ctl_status`: central enable/status register with per-input/per-output enable bits, 64-bit instruction format selection, PCI write-disable, completion waiting, max word sizing, timer, and chip revision. It has reduced-field variants for smaller SoCs such as `cn30xx` and `cn31xx`.
- `union cvmx_npi_dma_control`: programs DMA chunk size, low/high-priority enables, output attributes (`o_mode`, `o_es`, `o_ns`, `o_ro`), FPA queue selection, and writeback behavior.
- `union cvmx_npi_input_control` and `union cvmx_npi_output_control`: control packet round-robin, endian/no-snoop/relaxed-ordering attributes, CSR-vs-descriptor behavior, and output-side descriptor handling.
- `union cvmx_npi_int_enb` and `union cvmx_npi_int_sum`: broad fault/timeout/error bitmaps for queues, completions, PCI/parity conditions, and DMA activity.
- `union cvmx_npi_pci_*` groups embedded PCI configuration and transaction knobs inside the NPI address space.
- `union cvmx_npi_px_*` plus `port32`-`port35` instruction headers describe per-port queue state and default instruction metadata.

## Control flow
The file suggests a common programming sequence:
1. Configure packet input/output queue base addresses, sizes, descriptor counts, and buffer sizes using `BASE_ADDR_*`, `SIZE_INPUTX`, `NUM_DESC_OUTPUTX`, and `BUFF_SIZE_OUTPUTX`.
2. Program DMA staging addresses and ring accounting through `*_IBUFF_SADDR`, `*_DBELL`, `*_COUNTS`, `*_NADDR`, and `DMA_CONTROL`.
3. Select packet attributes with `INPUT_CONTROL`, `OUTPUT_CONTROL`, and per-port instruction header registers.
4. Enable selected ports in `CTL_STATUS`, then unmask faults via `INT_ENB`.
5. Use embedded PCI register macros to coordinate PCI configuration, arbitration, burst size, BAR1 mapping, and read timeout behavior when the NPI acts as the system’s PCI path.

## Dependencies
- Depends on Octeon addressing helpers such as `CVMX_ADD_IO_SEG`, but those are defined elsewhere.
- Depends on `uint64_t`/`uint32_t` and `__BIG_ENDIAN_BITFIELD`.
- Assumes companion code understands queue numbers, port numbering, and the PCI/NPI interaction model.

## Integration points
- Packet I/O initialization code uses the queue base/size and instruction header macros to bind software queues to NPI hardware rings.
- DMA servicing code integrates through the high/low-priority DMA state and doorbell registers.
- PCI-host or PCI-target support integrates through the `CVMX_NPI_PCI_*` register family and BAR1 mapping entries.
- Interrupt controllers and diagnostic code integrate through `INT_ENB`, `INT_SUM`, `RSL_INT_BLOCKS`, and BIST/debug CSRs.
- Memory-subindex registers integrate with indirect host-memory access or BAR/window translation logic.

## Risks
- The file mixes packet, DMA, and PCI concerns in one namespace, making misuse of similarly named registers likely.
- Multiple SoC-specific union layouts mean code must not assume the widest feature set on all Octeon families.
- Several control bits affect ordering/endian/attribute handling (`esr`, `nsr`, `ror`, output attribute fields); incorrect programming can produce subtle data corruption rather than obvious failures.
- Interrupt bitmaps are extremely dense, so incorrect masking or interpretation can hide faults or trigger noisy error handling.
- Address macros use different strides (`*16`, `*8`, `*4`) across families of registers; off-by-one indexing mistakes would target the wrong CSR.

## Test/build signals
- Build signal: the header should parse cleanly in an Octeon build that provides `CVMX_ADD_IO_SEG` and endianness definitions.
- Build signal: SoC-specific union variants show intended compile-time compatibility across CN30xx/CN31xx-era devices.
- Test signal: successful bring-up should be observable by nonzero queue configuration readback, sensible `PX_*` counts, and quiet `INT_SUM`.
- Test signal: DMA validation should exercise both low and high priority channels and verify completion/doorbell accounting.
- Test signal: PCI-path validation should include BAR1 programming, config-space access, and read-timeout behavior because those are explicitly surfaced here.
