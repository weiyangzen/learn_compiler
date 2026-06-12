# Research: sources/linux/include/linux/mlx5/mlx5_ifc_vdpa.h

## Purpose

This header defines mlx5 firmware command-interface layouts for vDPA/virtio-net queue emulation. It describes virtqueue object contexts, supported queue types, event modes, queue modification masks, queue states, receive queue table entries, and virtio queue counters.

## Important APIs/Data Structures

- `MLX5_VIRTIO_Q_EVENT_MODE_*` selects whether a virtio queue uses no MSI-X, QP-based events, or MSI-X events.
- `MLX5_VIRTIO_EMULATION_VIRTIO_QUEUE_TYPE_*` and capability bits distinguish split and packed virtqueue formats.
- `struct mlx5_ifc_virtio_q_bits` is the core virtqueue context: queue type/index/size, event routing, emulation mode, descriptor/used/available addresses, mkeys, UMEM descriptors, counter set, PD, and descriptor group mkey.
- `struct mlx5_ifc_virtio_net_q_object_bits` wraps queue state, VHCA identity, feature masks, dirty bitmap logging fields, hardware indices, TIS/QPN selection, and the nested virtqueue context.
- Create/destroy/query/modify input and output structs wrap general object command headers around the virtio-net queue object context.
- `MLX5_VIRTQ_MODIFY_MASK_*` controls which fields are valid during modification, including state, dirty bitmap parameters, queue addresses, indices, mkeys, feature bits, and virtio version.
- `struct mlx5_ifc_virtio_q_counters_bits` and its command wrappers expose received/completed descriptor counts and error counters.

## Control Flow

The intended lifecycle is object based: create a virtio-net queue object with an initialized `obj_context`, transition or update it with modify commands using explicit modify masks, query it for state and hardware indices, and destroy it when the virtqueue is removed. Counter objects have a parallel lifecycle of create, query, and destroy. Dirty logging fields are enabled and updated through the object context and corresponding modify-mask bits.

## Dependencies

The command wrappers depend on `struct mlx5_ifc_general_obj_in_cmd_hdr_bits` and `struct mlx5_ifc_general_obj_out_cmd_hdr_bits`, which are declared in the broader mlx5 IFC headers rather than in this file. The capability macros use `BIT()`, so kernel bitops-style definitions must be available before use.

## Integration Points

This header is consumed by mlx5 vDPA and virtio-net offload code that manages hardware virtqueues. It bridges virtio queue concepts such as split/packed rings, descriptor/available/used addresses, queue indices, and dirty logging to mlx5 general-object firmware commands. It also connects queue objects to mlx5 protection domains, memory keys, UMEM registration, event delivery, and hardware counters.

## Risks

Incorrect modify masks can silently leave stale hardware state or attempt unsupported field updates. Queue address, mkey, and UMEM fields are DMA-facing and must be consistent with registered memory. Dirty bitmap sizing/addressing must match migration logging expectations. The file contains a comment typo around "destroyed", but the functional risk is the sentinel `MLX5_VIRTIO_NET_Q_OBJECT_NONE` being distinguishable from all valid states.

## Test/Build Signals

Compilation should validate availability of mlx5 general object command headers and `BIT()`. Functional signals include virtio queue create/modify/query/destroy tests, split and packed queue coverage, MSI-X/QP/no-event mode coverage, live-migration dirty bitmap tests, and counter query checks after descriptor traffic and injected descriptor errors.
