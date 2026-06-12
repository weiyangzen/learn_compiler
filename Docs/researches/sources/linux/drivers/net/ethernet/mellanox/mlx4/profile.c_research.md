# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/profile.c

## Purpose

`profile.c` builds the HCA context-memory profile for mlx4 devices. Its single public function, `mlx4_make_profile`, translates requested resource counts and device capabilities into aligned memory regions, updates device capability counts, and fills `struct mlx4_init_hca_param` offsets used during HCA initialization.

## Important APIs and Data Structures

- `mlx4_make_profile(struct mlx4_dev *dev, struct mlx4_profile *request, struct mlx4_dev_cap *dev_cap, struct mlx4_init_hca_param *init_hca)`: computes context memory layout and returns total size or a negative error encoded in `u64`.
- Local `struct mlx4_resource`: temporary descriptor with `size`, `start`, `type`, `num`, and `log_num`.
- Resource enum entries cover QP, RDMARC, ALTC, AUXC, SRQ, CQ, EQ, DMPT, CMPT, MTT, and MCG.
- `res_name[]`: debug labels used when printing the computed profile.
- Inputs come from `struct mlx4_profile` requested counts and `struct mlx4_dev_cap` entry sizes/device limits.
- Outputs are written to `dev->caps`, `mlx4_priv(dev)->qp_table`, `mlx4_priv(dev)->mr_table`, and `init_hca`.

## Control Flow

The function allocates a temporary array of resource descriptors and scales `request->num_mtt` based on system RAM, ensuring enough MTTs for roughly twice physical memory while capping to device-imposed 32-bit limits. It fills each resource descriptor with entry size and requested count, choosing EQ count from physical caps in multifunction mode or from `min(max_eqs, MAX_MSIX)` otherwise.

Each resource count is rounded to a power of two, converted to `log_num`, multiplied by entry size, and given at least one page of memory. The descriptors are then sorted in decreasing total size so naturally power-of-two-sized regions can be packed without gaps while preserving alignment.

The sorted descriptors are assigned sequential `start` offsets and accumulated into `total_size`. If the required memory exceeds `dev_cap->max_icm_sz`, the function logs an error and returns `-ENOMEM`.

Finally, the function walks the descriptors by resource type and copies computed bases/log counts into `init_hca` and relevant runtime caps. It also derives RDMARC shift/max destination RDMA settings, MPT/MTT bases in `mr_table`, QP/CQ/SRQ/EQ counts, multicast group/hash sizing, and sets `dev->caps.num_pds` because PDs do not consume HCA context memory.

## Dependencies

- Uses `si_meminfo`, `roundup_pow_of_two`, `ilog2`, `min_t`, `max_t`, and `PAGE_SIZE`.
- Depends on device capability fields such as entry sizes, maximum EQs, maximum ICM size, system EQ flags, steering mode, and multicast entry sizing.
- Calls `mlx4_get_mgm_entry_size(dev)` for multicast group entry size and log encoding.
- Uses `mlx4_is_mfunc(dev)` and `dev->phys_caps.num_phys_eqs` for multifunction EQ sizing.
- Writes into private mlx4 tables through `mlx4_priv(dev)`.

## Integration Points

- HCA initialization consumes `init_hca` bases and log counts to program firmware context layout.
- `mr.c` consumes `dev->caps.num_mpts`, `dev->caps.num_mtts`, `mr_table.mpt_base`, and `mr_table.mtt_base`.
- `qp.c` consumes QP count, RDMARC base/shift, and special QP reservations derived from the profile.
- CQ, SRQ, EQ, and multicast-table setup code rely on the caps and base addresses assigned here.
- The number of PDs initialized in `pd.c` is set here to `MLX4_NUM_PDS`.

## Risks

- The function mutates `request->num_mtt` directly, so callers should not assume the requested profile remains unchanged.
- Returning `-ENOMEM` from a `u64` function relies on callers interpreting large unsigned error values correctly.
- Resource packing assumes power-of-two sizes and sorted descending order; changing count rounding or minimum sizing could introduce alignment gaps.
- System-RAM-driven MTT scaling can substantially increase required context memory and trigger profile failure on devices with small `max_icm_sz`.
- Multifunction EQ sizing differs from native mode; incorrect physical caps can produce mismatched init parameters.

## Test and Build Signals

- Build should verify `fw.h`, `mlx4.h`, and resource constants remain consistent with the local enum.
- Init logs should show resource profile debug lines and a final HCA context memory reservation without exceeding `max_icm_sz`.
- Tests should cover small and large memory systems, native and multifunction devices, device-managed and hash multicast steering, and caps with system EQ support.
- Failure testing should supply oversized requests and verify the profile rejects them before HCA initialization proceeds.
