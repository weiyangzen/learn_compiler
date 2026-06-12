# Research: sources/linux/drivers/soc/aspeed/aspeed-lpc-snoop.c

## Purpose
Implements ASPEED LPC snoop support, allowing the BMC to capture bytes written by the host to configured LPC I/O ports, commonly POST code port `0x80`.

## Important APIs/data structures
`struct aspeed_lpc_snoop` owns the parent syscon regmap, IRQ, clock, and two channels. Each `struct aspeed_lpc_snoop_channel` has a channel config, kfifo, waitqueue, and miscdevice. Static channel configs describe HICR5/HICRB enable bits and SNPWADR fields.

## Control flow
Probe validates the parent LPC binding, obtains the syscon regmap and clock, requests the shared IRQ, then reads `snoop-ports` DT entries and enables each channel. Enabling registers `/dev/aspeed-lpc-snoop0` or `1`, allocates the FIFO, programs the watched port, and sets enable/interrupt bits. IRQ reads and acknowledges HICR6 status, reads SNPWDR, pushes captured bytes into each channel FIFO, and wakes readers. Read blocks unless data is present or O_NONBLOCK is set.

## Dependencies
Depends on regmap/syscon, clock framework, miscdevice, kfifo, waitqueues, platform IRQs, and OF match data for AST2400 versus newer HICRB bits.

## Integration points
Binds to ASPEED LPC snoop child nodes under the LPC syscon. Userspace consumes snooped bytes through miscdevice reads or poll/select.

## Risks
FIFO overflow discards the oldest byte, so slow readers lose data. `aspeed_lpc_disable_snoop()` notes possible concurrent-reader safety concerns around deregister/free. Missing `snoop-ports` yields `-ENODEV`; only sequential channels from index 0 are enabled.

## Test/build signals
Build requires `CONFIG_ASPEED_LPC_SNOOP`. Runtime tests include miscdevice presence, blocking/nonblocking reads, poll wakeups, host writes to configured ports, and FIFO overflow behavior.
