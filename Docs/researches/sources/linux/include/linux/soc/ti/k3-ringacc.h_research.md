# Research: sources/linux/include/linux/soc/ti/k3-ringacc.h

## Purpose
Defines the Texas Instruments K3 Ring Accelerator API for allocating, configuring, resetting, and accessing hardware rings used by DMA and messaging subsystems.

## Important APIs/Data Structures
`enum k3_ring_mode` selects ring, message, or credentials mode. `enum k3_ring_size` selects element size. `struct k3_ring_cfg` stores ring size, element size, mode, flags, DMA device, and address-space select. APIs get a ringacc by phandle, request rings or pairs, reset/free rings, query ID/IRQ/size/free/occupancy/full status, push/pop head/tail, get TISCI device ID, and initialize DMA rings.

## Control Flow
A driver obtains the ring accelerator, requests a ring or pair, configures size/mode/memory, pushes descriptors or messages, pops completions, resets/frees rings during teardown, and may initialize DMA-specific ringacc data.

## Dependencies
Depends on device nodes, platform devices, DMA devices, TI SCI handles/resources, and K3 Ring Accelerator hardware.

## Integration Points
K3 UDMA, networking, and other TI SoC drivers use rings for descriptor queues and completion queues. Phandle lookup links clients to the provider.

## Risks
Ring mode and element size must match the hardware client. Shared rings require caller-side locking if needed. Some operations are unsupported in direct ring mode. DMA ring reset requires correct occupancy.

## Test/Build Signals
Build signals are K3 DMA/ring users compiling. Runtime signals include ring allocation/configuration, correct occupancy/free counts, push/pop ordering, valid IRQ numbers, and reset without descriptor loss.
