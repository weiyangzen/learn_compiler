# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/Makefile

## Purpose

This Makefile defines how the Broadcom/QLogic `bnx2x` 10-Gigabit Ethernet driver is built inside the Linux kernel tree. It maps kernel configuration options to the composite `bnx2x.o` module or built-in object and lists the implementation objects that form the driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_BNX2X) += bnx2x.o` declares `bnx2x.o` as the build product controlled by `CONFIG_BNX2X`.
- `bnx2x-y` lists the always-built objects: `bnx2x_main.o`, `bnx2x_link.o`, `bnx2x_cmn.o`, `bnx2x_ethtool.o`, `bnx2x_stats.o`, `bnx2x_dcb.o`, `bnx2x_sp.o`, and `bnx2x_self_test.o`.
- `bnx2x-$(CONFIG_BNX2X_SRIOV)` conditionally adds SR-IOV support objects: `bnx2x_vfpf.o` and `bnx2x_sriov.o`.

## Control Flow

The file is evaluated by Kbuild rather than by driver runtime code. When `CONFIG_BNX2X` is enabled, Kbuild creates the `bnx2x` composite object from the `bnx2x-y` list. If `CONFIG_BNX2X_SRIOV` is also enabled, the virtual-function/physical-function communication and SR-IOV implementation files are linked into the same driver object.

## Dependencies

- Depends on Linux Kbuild composite-object conventions.
- Depends on `CONFIG_BNX2X` and `CONFIG_BNX2X_SRIOV` from the kernel configuration.
- The named `.o` files must correspond to source files in the same directory and must agree on shared symbols declared in headers such as `bnx2x.h`, `bnx2x_cmn.h`, and SR-IOV headers.

## Integration Points

- Integrates this directory with the broader `drivers/net/ethernet/broadcom` build.
- Determines whether `bnx2x_cmn.c` and companion modules are linked into the final driver.
- Controls whether SR-IOV entry points are present in the final object, which affects symbols guarded by `CONFIG_BNX2X_SRIOV` in the source.

## Risks

- Omitting an object from `bnx2x-y` can produce unresolved symbols or remove a runtime feature while still compiling unrelated files.
- Adding SR-IOV-dependent objects unconditionally would break builds where SR-IOV support is disabled or where guarded declarations are not available.
- Object ordering can matter for initialization sections and duplicate symbol diagnostics, so changes should be kept minimal.

## Test/Build Signals

- Build signal: `CONFIG_BNX2X=y` or `m` should produce a linked `bnx2x` driver from the listed objects.
- Configuration signal: toggling `CONFIG_BNX2X_SRIOV` should include or exclude only `bnx2x_vfpf.o` and `bnx2x_sriov.o`.
- Failure signal: unresolved references during `bnx2x.o` link usually indicate a mismatch between this object list and declarations used by the implementation files.
