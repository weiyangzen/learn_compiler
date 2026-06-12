# Research: sources/linux/drivers/infiniband/hw/mana/wq.c

## Purpose
This file implements MANA receive WQ objects and RWQ indirection table hooks used mainly by raw-packet RSS QP creation.

## Important APIs/data structures
- `mana_ib_create_wq()` allocates `struct mana_ib_wq`, imports the userspace WQ buffer, and records WQE count and buffer size.
- `mana_ib_modify_wq()` returns unsupported.
- `mana_ib_destroy_wq()` destroys queue memory and frees the wrapper.
- `mana_ib_create_rwq_ind_table()` and `mana_ib_destroy_rwq_ind_table()` are no-op hooks because no provider-specific table state is stored.

## Control flow
WQ creation validates userspace command data, allocates a zeroed WQ wrapper, creates a DMA-backed queue from the provided buffer address/size, initializes metadata, and returns the embedded `ib_wq`. Destroy gets the provider WQ from the core object, destroys the queue DMA region/umem, frees the object, and returns success.

## Dependencies
The file depends on MANA ABI create-WQ udata, `mana_ib_create_queue()` and `mana_ib_destroy_queue()` from `main.c`, RDMA WQ and RWQ table APIs, and provider structures from `mana_ib.h`.

## Integration points
`device.c` installs WQ and RWQ indirection table operations. `qp.c` consumes WQs from `attr->rwq_ind_tbl` when creating raw-packet RSS QPs and later creates MANA RX WQ objects from their DMA regions.

## Risks
Modify WQ is intentionally unsupported. WQ creation assumes userspace provides a valid buffer size consistent with later RSS QP limits; deeper validation happens in QP creation. RWQ indirection tables carry no provider state, so lifecycle correctness depends on the RDMA core and referenced WQs.

## Test/build signals
Build validates MANA uverbs ABI structures. Runtime signals include successful WQ creation before RSS QP creation, queue DMA region transfer to `mana_create_wq_obj()`, and clean WQ destruction after RSS teardown.
