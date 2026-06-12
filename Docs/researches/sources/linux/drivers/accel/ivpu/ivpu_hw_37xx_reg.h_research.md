# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_37xx_reg.h

## Purpose
Defines the 37XX-generation host subsystem, host interface, CPU subsystem, doorbell, watchdog, power-island, and IRQ register offsets and bit masks used by IVPU low-level code.

## Important APIs/Data Structures
- Host subsystem control registers: clock, reset, hardware version, general control, and NoC QREQ/QACCEPT/QDENY.
- IRQ and IPC registers: `VPU_37XX_HOST_SS_ICB_STATUS_*`, `ICB_CLEAR_*`, `ICB_ENABLE_0`, and `TIM_IPC_FIFO_*`.
- Power and idle registers: AON power isolation/island/trickle/status and `VPU_37XX_HOST_SS_AON_VPU_IDLE_GEN`.
- Firmware boot registers: `VPU_37XX_HOST_SS_LOADING_ADDRESS_LO`.
- Host interface overrides: TCU/PTW snoop and cache overrides plus TBU MMU SSID validation bits.
- CPU subsystem registers: LEON RT vector control, watchdog, safe register, perf counter, and doorbells.

## Control Flow
There is no executable logic, but low-level 37XX flow depends on these definitions to:
1. Check NoC handshake state during host-subsystem configuration.
2. Toggle clocks, resets, power islands, idle generation, and DPU active state.
3. Program firmware entry/load addresses.
4. Enable TBU MMU SSID validation and configure snoop overrides.
5. Handle IPC, MMU, watchdog, and firewall interrupts.

## Dependencies
- Includes `<linux/bits.h>`.
- Consumed primarily by `ivpu_hw_ip.c`, and indirectly by other hardware-control files via helper macros.

## Integration Points
- `ivpu_hw_ip.c` selects this register map when `ivpu_hw_ip_gen(vdev) == IVPU_HW_IP_37XX`.
- `ivpu_hw_btrs.h` includes it because some shared low-level code needs both 37XX and 40XX namespaces available.

## Risks
- Register names encode generation-specific behavior; mixing them with 40XX code paths would be catastrophic.
- The file is large and mostly declarative, so copy/paste mistakes in offsets or masks would be hard to detect without runtime validation.

## Test/Build Signals
- Build signal is successful compilation of 37XX-specific register accesses.
- Runtime signals are correct bring-up, IRQ decoding, watchdog disable behavior, and doorbell/IPC operation on Meteor Lake-class hardware.
