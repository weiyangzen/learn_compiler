# Research: sources/linux/drivers/net/ethernet/intel/i40e/Makefile

## Purpose
Kbuild recipe for the Intel i40e Ethernet driver module. It selects the `i40e.o` composite object under `CONFIG_I40E`, adds local include paths, lists core object files, and conditionally includes DCB support objects.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)` and `subdir-ccflags-y += -I$(src)` make the driver source directory available for local headers.
- `obj-$(CONFIG_I40E) += i40e.o` registers the driver object with Kbuild.
- `i40e-y := ...` lists the component objects linked into `i40e.o`, including `i40e_adminq.o`, main, common, HMC, NVM, debugfs, diag, Tx/Rx, PTP, DDP, client, virtchnl PF, XSK, and devlink code.
- `i40e-$(CONFIG_I40E_DCB) += i40e_dcb.o i40e_dcb_nl.o` gates DCB additions.

## Control Flow
- Kbuild evaluates the config-dependent variables, compiles listed `.c` files into objects, and links them into the composite `i40e.o` module or built-in object.
- If `CONFIG_I40E_DCB` is enabled, DCB and DCB netlink support become part of the same composite object.

## Dependencies
- Depends on kernel Kbuild conventions and `CONFIG_I40E` / `CONFIG_I40E_DCB`.
- The object list depends on local headers such as `i40e.h`, `i40e_adminq.h`, `i40e_prototype.h`, and register/type headers included by the compiled units.

## Integration Points
- Integrates the i40e driver into the Linux network driver build under Intel Ethernet sources.
- Ensures `i40e_adminq.c` is always built with the driver, so AdminQ initialization and command submission are part of the base module.
- Conditional DCB objects match the declarations guarded by `CONFIG_I40E_DCB` in `i40e.h`.

## Risks
- Removing or misnaming an object breaks link-time resolution for declarations in `i40e.h` and other headers.
- Adding code that requires DCB symbols without matching the conditional object gate can break non-DCB builds.
- Include path changes can expose different headers or fail local include resolution.

## Test/Build Signals
- Build signal: `CONFIG_I40E=m` or `y` should compile and link every object in `i40e-y` into `i40e.o`.
- Optional build signal: enabling `CONFIG_I40E_DCB` should add `i40e_dcb.o` and `i40e_dcb_nl.o` without unresolved symbols.
