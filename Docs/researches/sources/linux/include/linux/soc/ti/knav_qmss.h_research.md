# Research: sources/linux/include/linux/soc/ti/knav_qmss.h

## Purpose
Declares TI Keystone Navigator Queue Manager Subsystem queue and descriptor-pool APIs.

## Important APIs/Data Structures
Queue ID sentinels select qpend, accumulator, or general-purpose queues. `KNAV_QUEUE_SHARED` marks shareable queues. `enum knav_queue_ctrl_cmd` defines control operations, and `struct knav_queue_notify_config` configures callbacks. APIs open/close/control queues, push descriptors, create/destroy pools, count/get/put/map/unmap descriptors, translate DMA to virtual descriptors, and test readiness.

## Control Flow
A client opens a queue, optionally configures notification, creates a descriptor pool, maps and pushes descriptors, receives/completes them through queues, returns descriptors, and closes/destroys resources.

## Dependencies
Depends on DMA addresses, devices, descriptor-pool implementation, and Keystone QMSS hardware.

## Integration Points
Navigator DMA, networking, and packet-processing drivers share descriptor pools and queues through this interface.

## Risks
Queue IDs and pool descriptors are shared resources. DMA mapping sizes must match descriptor contents. Notifications must be disabled or drained before queue close.

## Test/Build Signals
Build signals are QMSS users compiling. Runtime signals include readiness, queue open/control success, descriptor accounting, DMA map/unmap correctness, and callback delivery.
