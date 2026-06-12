# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_aux.c

## Purpose

`intel_dp_aux.c` implements the hardware AUX-channel transport for i915 DisplayPort/eDP ports. It provides the `drm_dp_aux.transfer` callback used for native DPCD and I2C-over-AUX transactions, selects per-platform AUX registers and programming bits, handles AUX power/PPS/latency sequencing, initializes and tears down AUX state, resolves AUX channel ownership from VBT/platform defaults, and wakes AUX waiters from the AUX IRQ handler.

## Important APIs and Data Structures

- Public APIs are `intel_dp_aux_init()`, `intel_dp_aux_fini()`, `intel_dp_aux_ch()`, `intel_dp_aux_irq_handler()`, `intel_dp_aux_pack()`, and `intel_dp_aux_fw_sync_len()`.
- `intel_dp_aux_transfer()` is installed as `intel_dp->aux.transfer`; it converts `struct drm_dp_aux_msg` requests into packed hardware transfers and returns payload sizes/replies to the DRM DP helper layer.
- `intel_dp_aux_xfer()` is the core transaction engine. It programs AUX data registers, starts the hardware send, waits for completion, clears status/error bits, retries clock dividers and send attempts, unpacks replies, and returns Linux error codes on busy, timeout, receive, invalid-size, or disconnected-port failures.
- Platform callback fields inside `struct intel_dp` are initialized here: `aux_ch_ctl_reg`, `aux_ch_data_reg`, `get_aux_clock_divider`, and `get_aux_send_ctl`.
- Register selector helpers cover VLV/CHV, G4x, ILK/PCH split, SKL, TGL/USBC, and XeLPDP AUX register layouts.
- Timing helpers include `intel_dp_aux_sync_len()`, `intel_dp_aux_fw_sync_len()`, and `g4x_dp_aux_precharge_len()`.

## Control Flow

`intel_dp_aux_init()` selects the AUX control/data register callbacks based on display generation and platform, selects clock-divider and send-control callbacks, initializes the DRM AUX object, allocates a descriptive AUX name, installs `intel_dp_aux_transfer()`, creates a CPU latency QoS request, and enables DPCD probing by default.

`intel_dp_aux_transfer()` builds the DP AUX header from request type, address, and size. For native/I2C writes it appends payload data when present and expects a one-byte reply plus an optional short-write count. For native/I2C reads it sends the address header and expects reply byte plus payload. Unsupported requests return `-EINVAL`.

`intel_dp_aux_xfer()` serializes access with the digital-port lock, rejects external-port transfers when live status says disconnected, takes the AUX power domain, locks PPS when eDP or VLV/CHV sequencing requires it, checks whether VDD was already on, forces low CPU latency, verifies PPS power, waits for stale `SEND_BUSY` to clear, validates the 20-byte hardware data-register limit, tries each supported AUX clock divider, and performs up to five send attempts for each divider. It handles timeout and receive-error retry rules, clears done/error status, validates receive length, unpacks up to 20 bytes, then restores QoS, VDD, PPS lock, power reference, and port lock.

`intel_dp_aux_ch()` chooses the AUX channel from VBT with fallback to platform default, rejects duplicate channel claims by other digital encoders, logs the source, and returns `AUX_CH_NONE` on conflict. `intel_dp_aux_irq_handler()` wakes the shared GMBUS/AUX wait queue so pending `intel_dp_aux_wait_done()` calls can complete.

## Dependencies

The file depends on DRM print and DP AUX helper infrastructure through `drm_dp_aux_init()` and `struct drm_dp_aux_msg`. It uses i915 display MMIO helpers (`intel_de_*`), display power domains, PPS power sequencing, DPCD probe control from `intel_dp.c`, Type-C/TBT alternate-mode state, platform quirks, AUX register definitions, uncore tracing, and the shared `display->gmbus.wait_queue`.

## Integration Points

- `intel_dp_init_connector()` calls `intel_dp_aux_init()` before connector/DDC setup and assigns `connector->dp.dsc_decompression_aux` to the resulting AUX object.
- `intel_dp_encoder_flush_work()` calls `intel_dp_aux_fini()` after MST/tunnel cleanup and PPS synchronization.
- All DPCD reads/writes, EDID-over-AUX, DSC/FEC capability reads, PCON programming, CEC-over-AUX, source OUI writes, power-state writes, and compliance transactions in `intel_dp.c` go through this AUX transport.
- The hotplug/AUX IRQ path calls `intel_dp_aux_irq_handler()` to wake transactions waiting for hardware completion.
- VBT parsing feeds `intel_dp_aux_ch()` through `intel_bios_dp_aux_ch()` and the digital-port setup path.

## Risks

AUX transactions are sensitive to power sequencing, locks, and latency. Missing PPS/VDD handling can break eDP DPCD/EDID reads, while missing AUX power-domain references can produce register timeouts. The digital-port live-status rejection avoids long external AUX timeouts but must not reject valid eDP transactions.

The hardware supports only five 32-bit data registers, so all transfer sizing depends on correct 20-byte checks and header/payload sizing. Incorrect receive-size handling can make the DRM DP helper retry the wrong condition or copy invalid data.

Platform register mapping is broad and generation-specific. A wrong AUX channel enum or display-version branch can target the wrong MMIO register, especially for Type-C/USBC and XeLPDP channel numbering.

The wait path uses the shared GMBUS wait queue and a 10 ms timeout. IRQ wakeups, polling status, and error-bit clearing must remain consistent or AUX can become noisy with `-EBUSY`, `-ETIMEDOUT`, or receive-error failures.

## Test and Build Signals

Build signals include successful compilation for old G4x/PCH-split, VLV/CHV, SKL, TGL Type-C, and XeLPDP display configurations. Runtime signals include AUX debug/error logs for timeout, receive error, not-started busy state, forbidden receive sizes, and VBT/default AUX channel assignment.

Useful validation includes EDID reads over AUX, DPCD capability reads, I2C-over-AUX short writes, HDCP AKSV native writes, eDP panel DPCD reads with VDD off/on transitions, Type-C/TBT AUX transactions, suspend/resume, hotplug disconnect during AUX access, and platforms with non-default or shared VBT AUX channel mappings.
