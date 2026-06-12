# Research: sources/linux/include/soc/fsl/dpaa2-global.h

## Purpose
Defines DPAA2 dequeue-result and congestion-state notification structures plus inline parsers. It provides common status decoding for DPIO store entries and software notifications.

## Important APIs/Data Structures
`struct dpaa2_dq` is a union covering common, dequeue, and state-change notification views. Inline helpers extract flags, pull-vs-static dequeue state, pull completion, sequence number, ODP ID, FQID, remaining byte/frame counts, frame queue context, embedded frame descriptor, and congestion state. Constants define dequeue status bits, masks, CSCN size/alignment, and congestion-state bit.

## Control Flow
DPIO store consumers iterate dequeue results, check status flags for valid frames or pull completion, read the embedded FD when present, and process queue context and counts. Notification consumers inspect the SCN state to determine congestion transitions.

## Dependencies
Includes Linux types/cpumask and local `dpaa2-fd.h`. It relies on endian helpers and on DPIO service code to fill the result memory.

## Integration Points
Included by `dpaa2-io.h` and DPAA2 networking/accelerator drivers that consume dequeue responses. It bridges hardware result entries to software callback and polling paths.

## Risks
Fields such as sequence number and ODP ID are only valid when their corresponding status flags are set. The embedded FD is accessed by casting a byte array, so the layout and alignment must remain hardware-compatible. Consumers must handle expired volatile dequeues separately from valid frames.

## Test/Build Signals
Build signals include DPAA2 I/O and consumers compiling. Runtime signals include pull dequeues completing with `EXPIRED`, valid-frame entries decoding the expected FQID/FD, congestion notifications reflecting state, and frame/byte counts matching queue state.
