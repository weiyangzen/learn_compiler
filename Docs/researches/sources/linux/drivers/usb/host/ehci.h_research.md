# Research: sources/linux/drivers/usb/host/ehci.h

## Purpose
`ehci.h` is the central private header for the Linux EHCI host-controller driver. It defines host-endian descriptor types, the controller state object, QTD/QH/iTD/siTD/FSTN hardware/software descriptors, periodic scheduling metadata, TT bandwidth data, endian-aware register/descriptor accessors, quirk flags, debugging macros, and public EHCI helper declarations used by bus-glue drivers.

## Important APIs/Data Structures
- `struct ehci_hcd` is the main per-controller state, including registers, locks, root-hub state, async and periodic schedule lists, unlink queues, descriptor pools, port bitmaps, timers, quirk flags, bandwidth arrays, TT list, and flexible platform-private storage.
- `enum ehci_rh_state` tracks whether the root hub/controller may be doing DMA.
- `enum ehci_hrtimer_event` defines timer events that must match arrays in `ehci-timer.c`.
- `struct ehci_qtd`, `struct ehci_qh_hw`, and `struct ehci_qh` model queue transfer descriptors and queue heads for control/bulk/interrupt traffic.
- `struct ehci_iso_stream`, `struct ehci_iso_sched`, `struct ehci_itd`, and `struct ehci_sitd` support high-speed and split isochronous scheduling.
- `struct ehci_per_sched` and `struct ehci_tt` represent periodic bandwidth reservation and transaction-translator budgets.
- Inline helpers include `hcd_to_ehci()`, `ehci_to_hcd()`, `ehci_readl()`, `ehci_writel()`, `cpu_to_hc32()`, `hc32_to_cpu()`, and quirk predicates.

## Control Flow
The header itself does not execute control flow, but it encodes the contracts used throughout the EHCI driver. Bus glue allocates `struct ehci_hcd` via HCD private storage and may set quirk flags before `ehci_setup()`. Queue code mutates QH/QTD fields under `ehci->lock`; scheduler code uses periodic shadows, bandwidth arrays, and TT lists; timer code dispatches events defined here; root-hub and suspend/resume code use root-hub state and port bitmaps.

## Dependencies
The header depends on Linux USB core types, EHCI register definitions from `<linux/usb/ehci_def.h>`, endian conversion APIs, MMIO accessors, hrtimer types, DMA pool/list primitives, and Kconfig options such as `CONFIG_USB_EHCI_BIG_ENDIAN_DESC`, `CONFIG_USB_EHCI_BIG_ENDIAN_MMIO`, `CONFIG_USB_EHCI_ROOT_HUB_TT`, `CONFIG_PPC_83xx`, `CONFIG_PPC_85xx`, `CONFIG_SOC_IMX28`, and `CONFIG_44x`.

## Integration Points
Every EHCI bus-glue driver includes this header to set capabilities, endian flags, TT flags, and driver overrides. Core files include it to share descriptor layouts and helper declarations. `struct ehci_driver_overrides` lets bus glue override reset and port-power behavior and allocate extra private data. The declared functions (`ehci_init_driver`, `ehci_setup`, `ehci_suspend`, `ehci_resume`, `ehci_hub_control`, etc.) form the internal API between glue layers and the core.

## Risks
Descriptor layout and alignment are hardware ABI: changing fields or alignment can break DMA. Endian helpers must match hardware flags and Kconfig support. Many state fields are protected by `ehci->lock`, and callers must honor the documented locking requirements. Timer enum ordering must stay synchronized with timer arrays. The flexible `priv[]` member must remain last in `struct ehci_hcd`, as glue drivers cast it to private structures. Quirk flags are numerous and are often set before core setup, so initialization ordering matters.

## Test/Build Signals
Build signals include sparse/endian checking for `__hc32`/`__hc16`, successful compilation across little-endian and big-endian MMIO/descriptor configurations, and glue drivers using `extra_priv_size` correctly. Runtime signals include valid DMA descriptors, correct schedule traversal, stable suspend/resume and timer behavior, and expected quirk behavior on platforms that set the corresponding flags.
