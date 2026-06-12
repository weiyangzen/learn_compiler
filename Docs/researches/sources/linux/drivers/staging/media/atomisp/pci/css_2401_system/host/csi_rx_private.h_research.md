# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx_private.h

## Purpose
Implements inline CSI RX private register access and state dump helpers for ISP2401.

## Important APIs/Data Structures
Provides frontend/backend register load/store helpers, frontend lane/state getters, backend state getter, and frontend/backend dump helpers. Uses `csi_rx_fe_ctrl_state_t` and `csi_rx_be_ctrl_state_t`.

## Control Flow
Register helpers compute addresses from frontend/backend base arrays plus register offsets. State getters read a sequence of control/status/LUT registers. Dump helpers print decoded fields for diagnostics.

## Dependencies
Depends on `rx_csi_defs.h`, `mipi_backend_defs.h`, `csi_rx.h`, `device_access.h`, `assert_support.h`, and `print_support.h`.

## Integration Points
Included by CSI RX host code that configures or inspects receiver frontends/backends.

## Risks
It is a header containing function bodies, so inclusion mode matters. Invalid ids or sentinel base addresses are assertion-protected. Register offsets must track hardware definitions exactly.

## Test/Build Signals
Compilation catches missing base/offset symbols. Runtime validation is accurate state dumps and successful CSI frontend/backend programming.
