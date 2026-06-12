# Research: sources/linux/sound/hda/controllers/intel.c

## Purpose
This file is the primary PCI HD-audio controller driver for Intel HDA-compatible controllers and many compatible PCI implementations from AMD/ATI, NVIDIA, VIA, Creative, Zhaoxin, Loongson, Glenfly, VMware, and others. It handles module parameters, PCI quirks, stream position workarounds, codec probing, display-audio integration, runtime/system PM, and PCI ID binding.

## Important APIs/Data Structures
- Module parameters include card index/id/enable, `model`, `position_fix`, `bdl_pos_adj`, `probe_mask`, `probe_only`, `jackpoll_ms`, `single_cmd`, `enable_msi`, optional patch firmware, beep mode, `dmic_detect`, `ctl_dev_id`, power-save controls, and snoop controls.
- The `AZX_DRIVER_*` enum identifies chipset families; `AZX_DCAPS_*` capability presets encode quirks such as MSI, snoop, PM runtime, position fixes, i915 component use, PIO commands, and retry probing.
- `driver_short_names[]`, PCI ID tables, deny lists, and quirk tables translate matched hardware into driver type and caps.
- `azx_create()`, `azx_first_init()`, `azx_probe()`, and `azx_probe_continue()` implement the main probe path.
- `pci_hda_ops` supplies controller callbacks for MSI reset fallback and IRQ position checking.

## Control Flow
`azx_probe()` first checks deny lists, card slot availability, module enable flags, and Intel DSP-driver arbitration. It creates an ALSA card, builds the `azx` controller through `azx_create()`, optionally binds display audio support, registers vga_switcheroo, and schedules delayed probe work unless the GPU audio function is disabled. `azx_probe_continue()` powers display resources, calls `azx_first_init()`, probes codecs, optionally applies patch firmware through `snd_hda_load_patch()`, configures codecs with retry support, registers the card, enables runtime PM, sets default power save, and completes probe waiters. Interrupt handling defers early or unstable period updates to `azx_irq_pending_work()`. PM callbacks stop/reinitialize the chip, manage WAKEEN, display power, i915 BCLK, and codec resume requests.

## Dependencies
The driver depends on PCI, DMA mapping, IRQ allocation, runtime PM, DMI/ACPI quirks, optional VGA switcheroo, optional i915/display audio component support, optional firmware patch loading, and shared HDA controller/common helpers. It also depends on `snd_intel_dsp_driver_probe()` to avoid binding the legacy HDA driver when a DSP/SOF driver should own the device.

## Integration Points
The file registers a `pci_driver` named by `KBUILD_MODNAME` with `azx_ids`. It integrates with the shared HDA core via `azx_bus_init()`, stream/page allocation, codec probe/configure helpers, common interrupt handler `azx_interrupt`, and exported sysfs/patch functionality. Display-audio integration flows through `snd_hdac_i915_init()`, display power helpers, and optional vga_switcheroo hooks. Patch firmware integration flows from the `patch[]` module parameter to `request_firmware()` and `snd_hda_load_patch()`.

## Risks
This driver is quirk-heavy: incorrect capability bits can break DMA coherency, MSI, stream tags, runtime PM, codec probing, or display audio. Probe is asynchronous, so teardown must synchronize delayed work and completion state. Runtime PM is blocked when codecs are powered, when display ELD notifications require the link, or when power-save deny lists apply. Position handling contains multiple hardware-specific fallbacks; bad `bdl_pos_adj` or position mode selection can cause missed or spurious PCM period updates. The PCI ID table is broad, including class matches, so deny lists and DSP arbitration are important to prevent binding unsuitable devices.

## Test/Build Signals
Build requires `CONFIG_SND_HDA_INTEL`; tracepoint compilation also verifies `intel_trace.h` include setup. Runtime signals include successful PCI match, `snd_intel_dsp_driver_probe()` selecting legacy/any, successful i915 binding for display-only controllers, nonzero codec mask or expected no-codec behavior, registered ALSA card, working suspend/resume/runtime PM, and absence of repeated "Unstable LPIB", "Cannot probe codecs", or IRQ timing workaround warnings.
