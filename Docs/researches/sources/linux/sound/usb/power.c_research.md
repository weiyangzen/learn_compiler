# Research: sources/linux/sound/usb/power.c

## Purpose
This file implements UAC3 power-domain discovery and state transitions for USB audio streams. It finds the power domain that owns a given entity ID and sends class-specific control requests to read and update that domain's D0/D1/D2 state.

## Important APIs/Data Structures
`snd_usb_find_power_domain(struct usb_host_interface *ctrl_iface, unsigned char id)` allocates and returns a `struct snd_usb_power_domain` describing the matching UAC3 power domain. `snd_usb_power_domain_set(struct snd_usb_audio *chip, struct snd_usb_power_domain *pd, unsigned char state)` reads the current power state and, when needed, writes a new one.

The important data structure is `struct snd_usb_power_domain`, declared in `power.h`, with the power-domain ID, D1-to-D0 and D2-to-D0 recovery times, and the owning control interface. The implementation parses `struct uac3_power_domain_descriptor`.

## Control Flow
Discovery allocates a zeroed power-domain object, iterates class-specific interface descriptors with `snd_usb_find_csint_desc(..., UAC3_POWER_DOMAIN)`, validates each descriptor as UAC3, and scans `baEntityID[]` for the requested entity. On match it records `bPowerDomainID`, recovery times, and `ctrl_iface`; otherwise it frees the object and returns `NULL`.

State changes compute the control-interface index from `snd_usb_ctrl_intf(pd->ctrl_iface)` and `pd_id`, read `UAC3_AC_POWER_DOMAIN_CONTROL` with `UAC2_CS_CUR`, and return immediately if already in the target state. Otherwise they write the requested state and, when entering D0, delay according to the previous low-power state recovery time.

## Dependencies
The file uses Linux USB audio descriptor definitions from `linux/usb/audio*.h`, allocation helpers such as `kzalloc_obj()`, local descriptor helpers from `helper.h`, and `snd_usb_ctl_msg()` from the USB audio helper layer. It relies on `struct snd_usb_audio` from `usbaudio.h`.

## Integration Points
`pcm.c` uses these helpers through `snd_usb_pcm_change_state()` to move stream power domains to D0 during hw_params/prepare, D1 on close/resume, and D2 during suspend. Format or descriptor parsing code can attach a discovered `snd_usb_power_domain` to `snd_usb_substream.str_pd`.

## Risks
Descriptor parsing trusts `bNrEntities` after descriptor validation; any validation gap could allow out-of-bounds reads. `snd_usb_power_domain_set()` treats unexpected previous states during D0 recovery as `-EINVAL` after the device has already accepted the state write. Recovery delays use `udelay(pd_*_rec * 50)`, so unusually large descriptor values can busy-wait longer than expected.

## Test/Build Signals
Build coverage requires UAC3 descriptor constants and helper declarations to match. Runtime signals include successful stream prepare/open on UAC3 devices with power domains, visible debug messages for state changes, and no failure logs such as "Can't get UAC3 power state" or "Can't set UAC3 power state". Suspend/resume testing on UAC3 hardware is the main behavioral validation.
