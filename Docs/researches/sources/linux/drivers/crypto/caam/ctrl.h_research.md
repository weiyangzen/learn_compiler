# Research: sources/linux/drivers/crypto/caam/ctrl.h

## Purpose
This header is the tiny public controller-facing interface for the CAAM backend. It currently exposes one cross-module global, `caam_dpaa2`, so other CAAM components can branch on the detected datapath architecture.

## Important APIs/Data Structures
- `extern bool caam_dpaa2;`: indicates whether the controller detected DPAA2-capable hardware.

## Control Flow
There is no runtime logic in the header. Runtime state is established in `ctrl.c`, where `caam_dpaa2` is defined and exported after reading controller compile-time parameters.

## Dependencies
- No direct includes beyond the include guard; consumers must already have the necessary type context for `bool`.

## Integration Points
- Included by `jr.c` and `intern.h`.
- Feeds into DMA mask selection and datapath-specific logic elsewhere in the driver stack.

## Risks
- The interface is minimal and globally scoped; misuse can encourage hidden coupling between modules instead of explicit capability plumbing.

## Test/Build Signals
- Build signal is simply successful linkage against the `caam_dpaa2` definition in `ctrl.c`.
- No standalone tests or runtime traces originate here.
