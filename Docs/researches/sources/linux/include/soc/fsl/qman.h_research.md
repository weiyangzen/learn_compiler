# Research: sources/linux/include/soc/fsl/qman.h

## Purpose
Declares the Freescale/NXP DPAA Queue Manager public API and hardware descriptor formats. It covers frame descriptors, scatter/gather entries, dequeue and message-ring entries, frame queue descriptors, congestion groups, portal management, FQ lifecycle, volatile dequeue, enqueue, resource allocation, and coalescing controls.

## Important APIs/Data Structures
Core structures include `qm_fd`, `qm_sg_entry`, `qm_dqrr_entry`, `qm_mr_entry`, `qm_fqd`, congestion/WRED threshold structures, management command structures, `qman_fq`, callback structs, and `qman_cgr`. Inline helpers manipulate 40/48-bit addresses, FD format/offset/length, SG final/ext/length/offset, FQD context/stashing/taildrop/destination, and CGR thresholds. Public APIs manage portal IRQ sources, affine portals, polling/static dequeue, FQ create/init/schedule/retire/OOS/enqueue/volatile dequeue/query, FQID/pool/CGRID allocation, CGR create/delete/update/query, probe state, and interrupt coalescing thresholds/periods.

## Control Flow
Drivers create FQ objects, initialize FQDs with destination/workqueue/context/taildrop settings, schedule queues, enqueue frame descriptors, process DQRR callbacks for dequeued frames, handle message-ring ERNs or FQ state notifications, retire and put queues out of service, and optionally manage congestion groups and pool channels. Portal APIs select CPU-affine portals and choose interrupt or polling processing.

## Dependencies
Includes Linux bitops and device headers and uses DMA address, endian, cpumask, list, and callback infrastructure. It interoperates with BMan buffers and DPAA hardware portals implemented outside the header.

## Integration Points
Used by DPAA Ethernet, crypto, packet-processing, and accelerator drivers. It is the queueing counterpart to BMan and is central to software portal operation and hardware queue state management.

## Risks
Many structures are hardware ABI with packed/aligned fields and limited-width IDs; endian conversion and masks are essential. FQ lifecycle has strict state requirements, and asynchronous retirement callbacks may occur before `qman_retire_fq()` returns. Taildrop and congestion thresholds use mantissa/exponent encodings that may round. Portal affinity rules must be respected for CGR deletion and polling/interrupt mode.

## Test/Build Signals
Build signals include DPAA QMan clients compiling. Runtime signals include portal probe readiness, successful FQ allocation/init/schedule/enqueue/dequeue, correct DQRR/MR callback demux, safe retire/OOS transitions, CGR congestion callbacks, and measurable coalescing configuration effects.
