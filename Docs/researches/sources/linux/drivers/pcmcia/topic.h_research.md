# Research: sources/linux/drivers/pcmcia/topic.h

## Purpose
Defines Toshiba ToPIC95/97/100 CardBus bridge registers and Yenta override helpers for voltage, zoom-video, and write-buffer quirks.

## Important APIs/data structures
Register constants describe socket, slot, card, interrupt, detection, register-control, miscellaneous, zoom-video, audio/video switch, ExCA interface, and PCI PPBCN fields. Static helpers are `topic97_zoom_video()`, `topic97_override()`, and `topic95_override()`.

## Control flow
For ToPIC97/100, override installs a zoom-video callback that toggles zoom-video and audio/video switch registers. For ToPIC95, override enables 3.3V support in ExCA interface control, marks Yenta to use ExCA/DF-style 16-bit power, and disables CardBus write buffers on early revisions if BIOS left them enabled.

## Dependencies
Included by `yenta_socket.c` under `CONFIG_YENTA_TOSHIBA`; depends on Yenta config/ExCA access helpers, `struct yenta_socket`, PCI config accessors, and Toshiba PCI IDs selected in the Yenta table.

## Integration points
Yenta binds `topic95_override()` or `topic97_override()` through `cardbus_type[]`. The ToPIC95 flags affect generic `yenta_set_power()` behavior for 16-bit cards.

## Risks
The ToPIC95 write-buffer workaround is revision-limited but changes PCI config to prevent lockups under load. Power flags alter generic 16-bit card voltage programming, so applying this override to the wrong bridge would affect card power.

## Test/build signals
Build requires Toshiba Yenta support. Runtime signals include Yenta selecting ToPIC type, optional log for disabled write buffers, functioning 3.3V cards on ToPIC95, and zoom-video register toggles on ToPIC97/100.
