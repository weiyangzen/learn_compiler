# Research: sources/linux/drivers/i3c/master/adi-i3c-master.c

## Purpose
This platform driver supports Analog Devices AXI I3C controller IP, implementing I3C/I2C transfers, DAA, CCCs, device table management, and IBI handling for the I3C core.

## Important APIs/Data Structures
- Register macros define command, response, FIFO, IRQ, IBI, device-character, speed-grade, PID, BCR, DCR, and dynamic-address fields.
- `struct adi_i3c_cmd` describes one hardware command and buffers.
- `struct adi_i3c_xfer` groups commands with completion state.
- `struct adi_i3c_master` embeds `i3c_master_controller`, RR slot bitmap, IBI slots, transfer queue, MMIO base, clock, SCL limits, and DAA address staging.
- `adi_i3c_master_ops` supplies the I3C core callbacks.

## Control Flow
Probe maps registers, enables clocks, obtains IRQ, checks the ADI AXI peripheral major version, clears enable/IRQ state, requests IRQ, initializes RR and IBI slots, enables command-result interrupts, and registers the I3C master. Bus init reads controller-provided PID/BCR/DCR/address fields, calls `i3c_master_set_info()`, and puts the controller in IBI listen mode. Transfers allocate a command array, fill command FIFO words, queue work under a spinlock, wait up to one second, and use the IRQ handler to drain command responses and complete the transfer. DAA precomputes dynamic addresses, enables DAA IRQ handling, sends ENTDAA, assigns addresses as the hardware asks, registers discovered devices, syncs device-character registers, sends DEFSLVS, and updates speed grade. IBI handling demultiplexes raw FIFO entries by dynamic address into generic IBI slots.

## Dependencies
- I3C master core, generic IBI pool helpers, and FIFO helpers from `internals.h`.
- ADI AXI version definitions from `linux/adi-axi-common.h`.
- Platform, MMIO, clock, IRQ, OF, and module APIs.

## Integration Points
- Registers as `compatible = "adi,i3c-master-v1"`.
- Attaches I3C and I2C devices by programming `REG_DEV_CHAR`.
- Implements CCC support filtering for the I3C core.
- Uses generic IBI pools and core ENEC/DISEC helpers for SIR enable/disable.

## Risks
- The unsupported-version path calls `dev_err_probe()` but does not return its value, so the probe continues after logging.
- Transfer timeout recovery toggles controller enable and restores only command IRQ masking, which may affect in-flight hardware state.
- IBI payload handling uses BCR-derived MDB length and stores only the MDB byte.
- RR slot allocation and free bitmap management must stay synchronized with core attach/detach callbacks.

## Test/Build Signals
- Build `CONFIG_ADI_I3C_MASTER`.
- Probe should map resources, request IRQ, and register the I3C master.
- Test CCCs, multi-command I3C transfers, I2C transfers, DAA with multiple devices, IBI request/enable/disable, IRQ-driven completion, and invalid peripheral-version behavior.
