# Research: sources/linux/drivers/infiniband/hw/mlx5/restrack.h

## Purpose
`restrack.h` is the small local declaration header for mlx5 IB resource tracking setup.

## Important APIs/Data Structures
- Includes `mlx5_ib.h` so the mlx5 IB device type is available.
- Declares `int mlx5_ib_restrack_init(struct mlx5_ib_dev *dev);`.

## Control Flow
- The header has no executable control flow. It provides the initialization symbol implemented in `restrack.c`.

## Dependencies
- Depends on the local mlx5 IB device definition from `mlx5_ib.h`.
- Consumers must link with `restrack.c`, which provides the declared function.

## Integration Points
- Device initialization code can include this header and call `mlx5_ib_restrack_init` to install mlx5-specific resource tracking operations on `dev->ib_dev`.
- `restrack.c` includes this header to keep its exported local prototype consistent.

## Risks
- Because this header exposes only one function, risk is mostly integration drift: changing the init signature must be coordinated with device setup and `restrack.c`.
- Including `mlx5_ib.h` from a small header can pull in substantial dependencies for any new consumer.

## Test/Build Signals
- Build success verifies that `mlx5_ib_restrack_init` has one definition with the matching signature.
- Runtime signal is the presence of mlx5-specific RDMA resource dump fields after device initialization.
