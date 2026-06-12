# Research: sources/linux/drivers/mailbox/arm_mhuv3.c

## Purpose
This driver registers an ARM Message Handling Unit version 3 mailbox controller. It handles both postbox/PBX sender frames and mailbox/MBX receiver frames, exposing MHUv3 hardware channels through the Linux mailbox framework. In the listed source, the implemented protocol surface is the doorbell extension; unsupported extensions are detected but not materialized as channels.

## Important APIs/Data Structures
- `struct mhuv3` owns the mapped frame, frame type, combined IRQ, mailbox controller, and extension table.
- Packed register layout structs such as `ctrl_page`, `pdbcw_page`, `mdbcw_page`, `mhu3_pbx_frame_reg`, and `mhu3_mbx_frame_reg` describe the MHUv3 MMIO window.
- `struct mhuv3_extension` carries per-extension channel count, base channel index, interrupt helpers, and OF translation hooks.
- `struct mhuv3_mbox_chan_priv` binds a mailbox channel to a hardware channel, doorbell bit, and protocol operation table.
- `mhuv3_sender_ops` and `mhuv3_receiver_ops` are the mailbox framework callbacks for PBX and MBX frames respectively.

## Control Flow
Probe maps the hardware registers, reads the block ID to classify the frame as PBX or MBX, validates the MHU architecture major version, optionally requests operational state, and initializes supported extensions. Doorbell extension init allocates one mailbox channel per doorbell bit per hardware channel. PBX setup either requests the combined IRQ for transfer acknowledgements or falls back to tx polling; MBX setup requires the combined IRQ. Send on PBX checks that a doorbell is not already pending, marks it pending under a spinlock, and writes the doorbell bit to the PBX set register. Combined PBX interrupts find the acknowledged channel and call `mbox_chan_txdone()`. Combined MBX interrupts find a receive source, optionally read in-band data, deliver it through `mbox_chan_received_data()`, then acknowledge via the protocol's `rx_complete`.

## Dependencies
The driver depends on platform resources, device tree compatible `arm,mhuv3`, named `combined` interrupts, the mailbox controller framework, MMIO accessors, bitfield helpers, devm allocation, spinlocks, and optional auto-operation support exposed by hardware registers.

## Integration Points
Device tree clients use three mailbox cells: extension type, channel window, and parameter. For the doorbell extension, the parameter is the doorbell bit. The driver registers exactly one mailbox controller per MHUv3 frame; whether clients get send or receive behavior depends on the frame type discovered at runtime.

## Risks
The code is sensitive to exact register layout and architecture revision; unsupported major versions fail probe. MBX frames cannot operate without a combined IRQ. Doorbell pending state must be kept coherent with both IRQ and polling completion paths. Unsupported extensions appear in capability registers but do not become usable channels unless their extension initializer is implemented.

## Test/Build Signals
Useful build signals are successful compilation of the packed register definitions and mailbox callbacks, plus probe logs showing PBX/MBX frame discovery. Runtime validation should cover PBX polling mode, PBX IRQ completion, MBX receive delivery, invalid OF cell rejection, and shutdown clearing pending/interrupt state.
