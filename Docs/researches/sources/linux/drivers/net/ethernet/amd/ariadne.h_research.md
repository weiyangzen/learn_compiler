# Research: sources/linux/drivers/net/ethernet/amd/ariadne.h

## Purpose

This header defines the Ariadne board's Am79C960 PCnet-ISA register map, status bits, descriptor formats, MC68230 PIT layout, and Zorro board offsets. `ariadne.c` uses it to program controller CSRs and ISACSRs, interpret RX/TX descriptors, configure media and LEDs, and locate the board's LANCE, PIT, boot ROM, and RAM regions.

## Important APIs/Data Structures

- `struct Am79C960` describes the PCnet-ISA address PROM, RDP/RAP, reset port, and ISACSR data port layout.
- CSR macros cover controller status, initialization, logical address filter, physical address, mode, ring base/length, chip ID, missed-frame count, and related PCnet registers.
- CSR0, CSR3, CSR4, CSR15, ISACSR2, and ISACSR5-7 bit macros define interrupt/status, feature, mode, media auto-select, and LED behavior.
- `struct RDRE` and `struct TDRE` define receive and transmit descriptor entries in board RAM.
- RX/TX flag macros such as `RF_OWN`, `RF_STP`, `RF_ENP`, `TF_OWN`, `TF_ERR`, and error flags `EF_*` define descriptor ownership, packet boundaries, and hardware error reporting.
- `struct MC68230` maps the Ariadne board's Motorola PI/T registers.
- `ARIADNE_LANCE`, `ARIADNE_PIT`, `ARIADNE_BOOTPROM`, `ARIADNE_RAM`, and size macros define board-relative regions.

## Control Flow

- The header has no executable code. Its register and flag definitions drive `ariadne_open()` hardware setup, `ariadne_interrupt()` CSR0 acknowledgement, `ariadne_rx()` descriptor consumption, TX completion handling, and multicast mode programming.
- Descriptor flow is ownership based: RX descriptors are initialized with `RF_OWN`, completed by hardware, consumed by software, and returned to hardware; TX descriptors are prepared by software then handed over with `TF_OWN | TF_STP | TF_ENP`.

## Dependencies

- The header assumes legacy kernel type aliases such as `u_short` and `u_char` are visible from including code.
- It is specific to the Am79C960 PCnet-ISA programming model and the Ariadne Zorro-II board layout.
- It is directly included by `ariadne.c`.

## Integration Points

- `struct Am79C960` is overlaid on `dev->base_addr` in the driver.
- `struct RDRE` and `struct TDRE` are embedded in the driver's board-RAM `struct lancedata`.
- Board offset macros are used with Zorro resource addresses to reserve and map device memory.
- ISACSR media and LED definitions integrate with the board's 10BASE-2/10BASE-T auto-selection and status outputs.

## Risks

- Register constants are already byte-swapped, so using them outside the driver's expected access pattern would program wrong CSR indexes.
- Descriptor status flags occupy the low byte of a 16-bit field; callers must consistently apply `lowb()` when checking ownership/status.
- The header lacks include guards in this snapshot.
- The PIT mapping is defined but not materially used by the current implementation, so it may be stale relative to hardware.

## Test/Build Signals

- Build signal: `ariadne.c` validates all structure/member references and macro names.
- Runtime signal: successful chip-ID reads through CSR88/CSR89 and correct TX/RX descriptor status handling show that byte-swapped CSR definitions are correct.
- Hardware signal: correct MAC registration and packet flow depend on `ARIADNE_LANCE` and `ARIADNE_RAM` offsets matching the board.
