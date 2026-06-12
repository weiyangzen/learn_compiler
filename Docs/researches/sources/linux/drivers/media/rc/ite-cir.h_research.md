# Research: sources/linux/drivers/media/rc/ite-cir.h

## Purpose
`sources/linux/drivers/media/rc/ite-cir.h` is the private hardware definition header for the ITE CIR driver. It declares the per-device state and operation tables used by `ite-cir.c`, and it centralizes register offsets, bit masks, FIFO sizing, carrier-frequency constants, and bridge protocol definitions for IT87/IT85/IT8708/IT8709 variants.

## Important APIs/Data Structures
- `struct ite_dev_params` is the model abstraction: it names the hardware model, defines I/O resource sizing, and supplies function pointers for IRQ decoding, RX/TX enablement, FIFO access, carrier programming, and hardware init/disable.
- `struct ite_dev` is the driver instance state shared by generic logic and hardware-specific helpers: PNP and rc-core handles, synchronization state, TX wait queues, carrier and duty-cycle settings, I/O base, IRQ, and selected params.
- Common constants include FIFO lengths (`ITE_TX_FIFO_LEN`, `ITE_RX_FIFO_LEN`), interrupt cause bits, baud divisor, carrier frequency limits, TX run-length flags, and demodulator allowance values.
- Register groups define direct IT87 offsets and masks, generic IT85 CIR bits, ITE8708 host-visible bridge registers, and ITE8709 SRAM bridge indices and commands.
- The header defines 166 preprocessor constants, making it the single source of truth for bit-level hardware programming in the C file.

## Control Flow
- The header has no executable control flow, but it shapes runtime dispatch by requiring every supported model to provide a complete `ite_dev_params` function table.
- RX/TX code in `ite-cir.c` calls only the generic operation pointers, then the selected hardware implementation translates those operations into the register layout defined here.
- Carrier and timing helpers in the C file use the frequency, pulse-width, and run-length constants here to derive register values and microsecond durations.

## Dependencies
- Depends on Linux kernel types supplied by users of the header, including `struct pnp_dev`, `struct rc_dev`, `spinlock_t`, `wait_queue_head_t`, `u8`, and `bool`.
- The register definitions are consumed by `ite-cir.c`; this header is not a public UAPI and should remain synchronized with that driver only.
- Hardware comments cite IT8712F and IT8512E/F datasheet behavior, especially for inaccessible CIR registers bridged through microcontroller/SRAM mechanisms.

## Integration Points
- `ITE_DRIVER_NAME` supplies the PNP driver name and I/O-region owner string used by `ite-cir.c`.
- `ITE_BITS_TO_US()` couples raw sampled bits to rc-core event durations through the module-level `sample_period` and baud divisor.
- `ITE_IRQ_*` cause bits provide a hardware-neutral interrupt vocabulary between model-specific IRQ readers and the generic ISR.
- Register masks are used by model-specific functions such as `it87_set_carrier_params()`, `it8708_init_hardware()`, and `it8709_wr()/rr()`.

## Risks
- Bit-mask or register-offset mistakes can silently misprogram hardware, often presenting as missing interrupts, wrong carrier modulation, or stuck RX/TX FIFOs.
- The operation table contract is implicit; a missing or incorrectly assigned function pointer in `ite_dev_descs[]` would fail at runtime rather than at compile time.
- Several constants encode hardware timing assumptions; changing them requires validation on all supported ITE variants.
- Because the header mixes several related hardware layouts, similarly named IT87 and IT85 fields can be confused during maintenance.

## Test/Build Signals
- A successful build of `ite-cir.c` is the primary compile-time check for structure fields, operation pointer signatures, and constant names.
- Sparse or compiler warnings around integer sizes, bit operations, and function pointer initializers are useful signals for this header.
- Runtime hardware tests should cover at least one direct IT87 device and one bridged IT8512-family device, because the same generic driver relies on different register definitions from this file.
