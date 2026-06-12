# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/Makefile

## Purpose

This Makefile defines how the mlx5 core driver and related mlx5 modules are assembled from object files. It maps Kconfig symbols to object lists for the base core, Ethernet netdev support, E-Switch and TC offloads, accelerations, steering implementations, subfunctions, DPLL, and optional platform integrations.

## Important APIs and Data Structures

This file's primary "data structures" are kbuild variables:

- `subdir-ccflags-y += -I$(src)`: adds the mlx5 core directory to include lookup paths.
- `obj-$(CONFIG_MLX5_CORE) += mlx5_core.o`: builds the main mlx5 core object when enabled.
- `mlx5_core-y`: base object list, including `main.o`, `cmd.o`, `cq.o`, `alloc.o`, `eq.o`, `fw.o`, `pagealloc.o`, `devlink.o`, diagnostic files, and common libraries.
- `mlx5_core-$(CONFIG_...) += ...`: conditional object lists for Ethernet, ARFS, RXNFC, DCB, E-Switch, TC, bridge, HWMON, MPFS, VXLAN, PTP, Hyper-V, IPoIB, FPGA, MACsec, IPsec, TLS, PSP, software steering, hardware steering, subfunctions, and TPH.
- `obj-$(CONFIG_MLX5_DPLL) += mlx5_dpll.o` and `mlx5_dpll-y := dpll.o`: separate DPLL target.

## Control Flow

Kbuild first decides whether `mlx5_core.o` is built from `CONFIG_MLX5_CORE`. The unconditional `mlx5_core-y` base list provides the core device, command, event, CQ, allocation, firmware, port, memory, flow steering core, diagnostics, devlink, and utility functionality.

Additional object lists are appended when corresponding Kconfig symbols are enabled. Ethernet support adds netdev queues, RX/TX, XDP, stats, reporters, devlink, PTP, QoS, traps, XSK, and crypto/common support. E-Switch and classifier/action symbols append representor, tunnel, TC action, chain, meter, bridge, ACL, and eswitch offload files. Steering objects are split into software-managed and hardware-managed directories.

Some conditional blocks use `ifneq ($(CONFIG_SYMBOL),)` instead of `mlx5_core-$(CONFIG_SYMBOL)`, notably for TC connection tracking and VXLAN, so both built-in and module-style nonempty values include the listed files.

## Dependencies

The Makefile consumes Kconfig symbols from the adjacent `Kconfig` file and broader kernel configuration. It depends on kbuild semantics for composite objects, conditional expansion, and module/built-in selection. Object lists imply source dependencies across `en/`, `esw/`, `lag/`, `lib/`, `diag/`, `fpga/`, `steering/sws/`, `steering/hws/`, `sf/`, and other mlx5 subdirectories.

For this work item, it directly confirms that `cmd.o`, `cq.o`, and `alloc.o` are part of the base `mlx5_core-y` object list whenever `MLX5_CORE` is built.

## Integration Points

This file is the build integration point between Kconfig decisions and compiled mlx5 functionality. It also controls which optional feature directories participate in the `mlx5_core.o` link, so symbol visibility and link order issues surface here.

The DPLL support is integrated as a separate composite object rather than inside `mlx5_core.o`. Most other features are folded into `mlx5_core.o` when enabled.

## Risks

Adding an object under the wrong symbol can compile code without its required subsystem dependency or omit code even when a feature is enabled. Duplicate or misordered object additions can create link errors or subtle initialization dependencies. The use of `ifneq` for some options means any nonempty value includes objects, so configuration assumptions must match kbuild behavior.

Because the base list is broad, changes to files like `cmd.o`, `cq.o`, or `alloc.o` affect all builds with `MLX5_CORE`, even without Ethernet support.

## Test and Build Signals

The most direct signals are kbuild matrix builds for `MLX5_CORE=y/m`, `MLX5_CORE_EN`, `MLX5_ESWITCH`, TC offloads, steering modes, accelerations, subfunctions, and `MLX5_DPLL`. Link errors indicate missing object dependencies or incorrect Kconfig gating. `make V=1` can verify that expected objects are included for a given configuration.
