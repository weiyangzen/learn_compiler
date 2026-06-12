# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/st.c

## Purpose
This file manages PCIe TPH Steering Tag indices for mlx5 memory keys. It enables TPH when supported, allocates shared ST table entries per CPU/memory type, and provides reference-counted deallocation.

## Important APIs/Data Structures
Public APIs are `mlx5_st_create`, `mlx5_st_destroy`, `mlx5_st_alloc_index`, and `mlx5_st_dealloc_index`. `struct mlx5_st` stores a mutex, xarray allocation limits, an xarray from ST index to `struct mlx5_st_idx_data`, and a direct-mode flag. `struct mlx5_st_idx_data` stores the hardware steering tag and a refcount.

## Control Flow
Creation first checks mlx5 mkey TPH capability, reuses the parent device ST object for SFs, verifies the PCI TPH capability, determines direct versus table mode, enables TPH in ST DS mode, and initializes the object. In table mode, index zero is reserved for non-TPH cases and allocation limits cover the remaining entries.

Allocation asks PCIe for a CPU steering tag. In direct mode that tag is returned directly. In table mode, the mutex protects a search for an existing matching tag; if found, its refcount is incremented and its index returned. Otherwise, a new xarray entry is allocated, the PCI TPH table entry is programmed, and the new index is returned. Deallocation ignores direct mode; table mode decrements the refcount and erases the xarray entry when it reaches zero.

## Dependencies
The file depends on `CONFIG_PCIE_TPH` declarations in `mlx5_core.h`, PCIe TPH helpers (`pcie_enable_tph`, `pcie_tph_get_cpu_st`, `pcie_tph_set_st_entry`, etc.), xarray allocation, mutexes, refcounts, and SF parent-device behavior under `CONFIG_MLX5_SF`.

## Integration Points
Core setup stores the result of `mlx5_st_create` in `dev->st`, and memory-key users call the exported alloc/dealloc functions to populate mkey TPH steering tag fields. SF devices share their parent physical device's ST state.

## Risks
Failure to deallocate table-mode indices leaks xarray entries and triggers a destroy warning. Direct mode returns raw tags and performs no refcounting, so callers must tolerate zero-cost deallocation. SF destroy skips the shared object, so parent lifetime must outlive SF users. The code leaves PCI config table entries programmed after xarray erase, relying on no mkey referring to the entry.

## Test/Build Signals
Build with `CONFIG_PCIE_TPH` and optional `CONFIG_MLX5_SF`. Tests should cover no capability, direct mode, table mode duplicate tag sharing, table exhaustion, PCI programming failure unwind, deallocation of unknown indices, and destroy warnings for leaked entries.
