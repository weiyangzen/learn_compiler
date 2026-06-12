# Research: sources/linux/drivers/usb/gadget/function/u_tcm.h

## Purpose
This header defines option state for the USB target core module storage gadget function.

## Important APIs and Data Structures
`struct f_tcm_opts` embeds a USB function instance, optional dependent module pointer, dependency mutex, readiness/attach/dependency flags, and callbacks used to register or unregister TCM-backed composite behavior.

## Control Flow
TCM option setup records dependency information and readiness. When a target portal group is created, a dependent module reference can be acquired; when dropped, it can be released. Bind paths check `can_attach` and readiness, while legacy gadget disappearance uses the register/unregister callbacks.

## Dependencies
The header depends on USB composite declarations, module reference management, and mutex support. The storage target behavior is implemented by the TCM function and target core code.

## Integration Points
`f_tcm.c` uses this state to bridge USB gadget function instances with target core lifecycle. Programmatic users of the newer function registration interface must provide sensible callbacks, as the file comments warn.

## Risks
Dependency module references must be balanced under `dep_lock`. Incorrect `ready` or `can_attach` state can allow binding before target configuration is valid. Missing callbacks in programmatic use can leave legacy composite behavior unregistered or unremoved.

## Test and Build Signals
Build signal is TCM gadget compilation. Runtime validation includes target portal group create/drop with module refcount changes, bind refusal until ready, successful attach when configured, callback execution for legacy paths, and clean unregistration.
