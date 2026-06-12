# Research: sources/linux/drivers/infiniband/hw/mlx5/dmah.h

## Purpose
This header defines the mlx5 private wrapper for RDMA DMA handle objects. It connects generic `struct ib_dmah` objects to mlx5-specific PCIe TPH steering tag state.

## Important APIs/Data Structures
- `struct mlx5_ib_dmah` embeds `struct ib_dmah` and stores a `u16 st_index` allocated from mlx5 steering-tag resources.
- `to_mdmah()` converts a generic `ib_dmah` pointer to the mlx5 wrapper.
- `mlx5_ib_dev_dmah_ops` is declared as the device operations table implemented in `dmah.c`.

## Control Flow
There is no runtime flow in this header. The conversion helper is used by allocation and deallocation operations to access mlx5-specific state from the RDMA core object.

## Dependencies
The header includes `mlx5_ib.h`, which supplies mlx5 IB types and kernel container helpers. It depends on RDMA core definitions for `struct ib_dmah`.

## Integration Points
The exported operations table is attached to the mlx5 IB device elsewhere so RDMA core DMAH allocation calls reach `dmah.c`. The wrapper object stores mlx5 hardware steering-tag state across alloc and dealloc.

## Risks
The `to_mdmah()` helper assumes the passed object is embedded in `struct mlx5_ib_dmah`; using it with a non-mlx5 object would corrupt interpretation. Lifetime is tied to RDMA core object allocation, so deallocation must release `st_index` only when it was actually allocated.

## Test/Build Signals
Compilation verifies the wrapper layout and operation-table declaration. Functional validation is allocation and deallocation of DMAH objects with and without steering-tag fields, checking that the mlx5 steering-tag allocator is called only for valid complete TPH inputs.
