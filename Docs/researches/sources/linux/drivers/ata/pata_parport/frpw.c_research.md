# Research: sources/linux/drivers/ata/pata_parport/frpw.c
## Purpose
This backend supports the older Freecom Power parallel ATA adapter. It contains extra logic to distinguish between Xilinx-based and ASIC-based implementations because their supported transfer modes differ.

## Important APIs/Data Structures
Key routines are `frpw_test_pnp()`, `frpw_test_proto()`, the register and block transfer callbacks, and the `struct pi_protocol frpw` registration object. `pi->private` is used as a packed field carrying both the port number and the detected chip flavor.

## Control Flow
When the core probes this backend, `frpw_test_proto()` first ensures that `frpw_test_pnp()` has determined whether the hardware is the Xilinx or ASIC variant. The function then rejects unsupported mode/chip combinations, performs register echo tests, reads a scratch block, and only then allows the adapter to attach.

## Dependencies
The file depends on the generic `pata_parport` interfaces and raw parallel-port helper macros. It optionally supports a hard reset path behind `FRPW_HARD_RESET`, though that path is disabled by default and intentionally called out as potentially unsafe.

## Integration Points
Registration uses the helper macro like the simpler backends, but this file integrates more deeply with the core probe path through its `test_proto` callback. The final adapter log exposes the Xilinx-versus-ASIC distinction so userspace can tell which compatibility branch was taken.

## Risks
The `pi->private` encoding is ad hoc and easy to misuse because it mixes unrelated state into one integer. The optional hard-reset support can disturb other devices, and even without it the runtime mode matrix depends on PNP detection being correct, so a mis-detected adapter can be rejected or run with the wrong transfer path.

## Test/Build Signals
The backend emits explicit debug output showing the detected chip flavor and protocol-test results. The attachment log also reports both the mode and the detected implementation type, which is the clearest signal that the probe logic selected the intended branch.
