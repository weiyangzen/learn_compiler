# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global2_avb.c

## Purpose
`global2_avb.c` implements indirect AVB/PTP/TAI register access through Global2 AVB command/data registers for 6165, 6352, and 6390-style command encodings.

## Important APIs/data structures
The exported objects are `mv88e6352_avb_ops`, `mv88e6165_avb_ops`, and `mv88e6390_avb_ops`, each filling `struct mv88e6xxx_avb_ops` callbacks for per-port PTP, global PTP, and TAI read/write access. Internal helpers are `mv88e6xxx_g2_avb_wait()`, `mv88e6xxx_g2_avb_read()`, and `mv88e6xxx_g2_avb_write()`.

## Control flow
Reads wait for AVB BUSY clear, reject snapshots longer than four 16-bit words, issue a READ or READ_INCR command, wait again, then read the AVB data register repeatedly. Writes wait, write the data register, issue a WRITE command, and wait for completion. Per-generation wrappers construct command words with the right op encoding and special port numbers for PTP global and TAI global blocks.

## Dependencies
This file depends on `global2.h` register definitions and `mv88e6xxx_g2_read()`, `mv88e6xxx_g2_write()`, and `mv88e6xxx_g2_wait_bit()` from `global2.c`. It uses Linux bitfield helpers for BUSY bit shifting.

## Integration points
`hwtstamp.c` calls these ops through `chip->info->ops->avb_ops` to program PTP ethertype, message type masks, per-port PTP enablement, and timestamp status registers. PTP clock support also uses global PTP/TAI accessors through the same ops table.

## Risks
The hardware snapshot limit is four words; callers requesting longer reads receive `-E2BIG`. The 6352 and 6390 op/port encodings differ, so assigning the wrong `avb_ops` table to a chip will access the wrong block or command. All operations require caller-side register serialization.

## Test/build signals
Runtime signals include hwtstamp setup succeeding, PTP global and per-port registers readable/writable, RX/TX timestamp reads returning coherent four-word blocks, and 6165/6352/6390 variants using the correct TAI/PTP global port fields.
