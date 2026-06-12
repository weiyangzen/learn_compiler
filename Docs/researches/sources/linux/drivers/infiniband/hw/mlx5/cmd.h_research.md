# Research: sources/linux/drivers/infiniband/hw/mlx5/cmd.h

## Purpose
`cmd.h` declares the mlx5 RDMA-provider command wrapper interface implemented by `cmd.c`. It gives sibling source files a shared API for common firmware commands without exposing command-buffer construction at each call site.

## Important APIs/Data Structures
- The header includes `mlx5_ib.h`, `<linux/kernel.h>`, and `<linux/mlx5/driver.h>` for `struct mlx5_ib_dev`, `struct mlx5_core_dev`, integer types, and command helpers.
- It declares wrappers for special mkeys, congestion query, PD deallocation, TIR/TIS/RQT destruction, transport domain allocation/deallocation, multicast group attach/detach, XRCD allocation/deallocation, MAD IFC, UAR allocation/deallocation, and VUID query.
- Shared argument types include `struct mlx5_ib_dev`, `struct mlx5_core_dev`, `union ib_gid`, `u32`, `u16`, and `bool`.

## Control Flow
There is no runtime control flow in the header. Compile-time inclusion exposes prototypes so each caller can link against `cmd.c` and receive type checking for firmware command wrappers.

## Dependencies
The header depends on the mlx5 RDMA private header and mlx5 core driver definitions. It must stay synchronized with `cmd.c` definitions and with callers that pass resource identifiers, UIDs, GIDs, MAD buffers, and output storage.

## Integration Points
`cmd.h` is included by `cmd.c` and by other mlx5 provider files, including congestion debugfs code. It is part of the internal interface between high-level RDMA operations and low-level mlx5 core command execution.

## Risks
Prototype drift between this header and `cmd.c` will break compilation. Changing return types can silently alter cleanup behavior, especially for destroy helpers that currently return `void`. Since the header includes broad private mlx5 headers, it also propagates their dependencies to every source file that includes it.

## Test/Build Signals
Compilation of all mlx5 provider objects is the primary signal. Warnings about missing prototypes, incompatible pointer types, or implicit declarations indicate this header is out of sync with `cmd.c` or callers.
