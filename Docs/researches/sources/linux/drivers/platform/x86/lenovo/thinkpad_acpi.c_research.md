# Research: sources/linux/drivers/platform/x86/lenovo/thinkpad_acpi.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_84facec9ba45_0001: lines 1-9941
- chunk_7fd3da9d0641_0002: lines 9942-12275

## Synthesized Findings

### chunk_84facec9ba45_0001 lines 1-9941

# Chunk Research: chunk_84facec9ba45_0001

Source path: `sources/linux/drivers/platform/x86/lenovo/thinkpad_acpi.c`
Line range: 1-9941

## Scope

This chunk covers the first 9941 lines of the ThinkPad ACPI platform driver. It includes the driver-wide data model, ACPI/procfs/sysfs helpers, rfkill infrastructure, firmware version and quirk tables, and most early subdrivers: metadata, hotkey/input, Bluetooth, WWAN, UWB, optional video switching, keyboard backlight, ThinkLight, CMOS commands, generic LEDs, beep, thermal sensors, native brightness/backlight, optional ALSA/EC volume, fan hwmon/control, mute LEDs, and the beginning of battery charge-control support.

The chunk ends at `static DEVICE_ATTR_RW(charge_control_start_threshold);` in the battery wear-control sysfs section. The remaining battery attribute declarations, battery hook registration, battery subdriver init/exit, later sensor/platform-profile/privacy-screen subdrivers, attribute-group aggregation, platform-driver registration, and module init/exit infrastructure are outside this chunk.

## APIs And Entry Points

Driver-wide helpers and infrastructure visible here include:

- `tpacpi_check_quirks()`, `tpacpi_is_lenovo()`, and `tpacpi_is_ibm()`: match `thinkpad_id` vendor/BIOS/EC fields against per-feature quirk tables.
- `acpi_evalf()`: compact ACPI method evaluator using a small format language (`d` integer result/argument, `v` void result, leading `q` for quiet failure).
- `acpi_ec_read()`, `acpi_ec_write()`, and `issue_thinkpad_cmos_command()`: wrap legacy ACPI EC methods, direct EC access, and CMOS command methods.
- `drv_acpi_handle_init()`, `tpacpi_acpi_handle_locate()`, `dispatch_acpi_notify()`, and `setup_acpi_notify()`: locate ACPI handles/devices and wire ACPI notifications to `struct ibm_struct` subdrivers.
- `dispatch_proc_show()`, `dispatch_proc_open()`, and `dispatch_proc_write()`: common `/proc/acpi/ibm/*` read/write dispatch to per-subdriver callbacks.
- PM/shutdown dispatchers call each registered subdriver's `suspend`, `resume`, and `shutdown` hook.
- `parse_strtoul()`, `tpacpi_disable_brightness_delay()`, and deprecated-attribute warning helpers support sysfs/procfs parsers and user-visible warnings.

Feature entry points visible in this chunk include:

- Rfkill core: `tpacpi_new_rfkill()`, `tpacpi_destroy_rfkill()`, rfkill `.set_block`, deprecated per-radio sysfs helpers, and procfs helpers.
- Hotkeys: `hotkey_init()`, `hotkey_notify()`, `hotkey_suspend()`, `hotkey_resume()`, `hotkey_exit()`, `hotkey_read()`, `hotkey_write()`, input-device open/close, sparse-keymap event reporting, optional NVRAM poll thread, adaptive keyboard controls, tablet/radio switch sysfs, wakeup sysfs, and doubletap sysfs.
- Radios: Bluetooth, WWAN, and UWB init/get/set/exit paths backed by HKEY ACPI methods and rfkill.
- Optional video: output-switch status/set/cycle, automatic switching, display expansion, procfs read/write, and exit restoration.
- LEDs/lights: keyboard backlight LED class device, ThinkLight LED class device, CMOS command sysfs/procfs, generic ThinkPad LED class devices, beep procfs, and mute/micmute trigger LEDs.
- Thermal: thermal-mode detection, `thermal_get_sensor()`, `thermal_get_sensors()`, hwmon `temp*_input`, optional labels, and procfs sensor dump.
- Brightness: native backlight class device, EC/NVRAM/UCMS-step setters, ACPI `_BCL` capability detection, suspend/shutdown NVRAM checkpointing, and procfs compatibility writes.
- Volume: optional ALSA card/control registration, EC mute/volume reads/writes, Lenovo software mute mode, NVRAM checkpointing, hotkey notification, suspend/resume/shutdown/exit, and procfs compatibility writes.
- Fan: access-mode detection, fan speed/status reads, level/speed/enable/disable setters, hwmon `pwm1*` and `fan*_input` attributes, watchdog driver attribute, suspend/resume restoration, and procfs command parsing.
- Battery: ACPI charge-threshold/behaviour get/set/probe helpers and first sysfs show/store wrappers for charge threshold and charge behaviour.

## Data Model And Static Configuration

- `struct ibm_struct` is the local subdriver contract: each feature has a name, optional `/proc` read/write callbacks, lifecycle hooks, optional ACPI notify descriptor, and flags recording init/proc/notify state. The actual registration loop is outside this chunk.
- `struct ibm_init_struct` pairs module-parameter text, init callback, default procfs mode, and `ibm_struct` data for later initialization.
- `tp_features` is the central capability/quirk bitmap. This chunk sets flags for hotkey support, masks, wireless switch, tablet mode source, keyboard/ThinkLight support, brightness quirks, WAN/UWB/Bluetooth, fan quirks, battery primary-forcing, adaptive keyboard, keyboard language, and doubletap.
- `thinkpad_id` stores vendor, BIOS/EC model and release, and DMI model strings. It is populated by later probing code outside this range but is consumed by every quirk table in this chunk.
- ACPI handles are declared through `TPACPI_HANDLE()`, including `ecrd`, `ecwr`, `cmos`, `hkey`, video, light, beep, fan, and other feature-specific handles.
- Firmware event constants enumerate HKEY events for hotkeys, wakeups, dock/bay events, lid/tablet/pen, thermal/AC alarms, rfkill, camera shutter, trackpoint doubletap, profile toggles, and adaptive keyboard rows.
- Hotkey state is split among firmware-supported mask (`hotkey_all_mask`), original firmware mask, reserved mask, driver-needed mask, userspace-visible mask, current ACPI mask, and optional NVRAM poll source mask.
- Rfkill state is represented by `struct tpacpi_rfk` objects in `tpacpi_rfkill_switches[]`, one each for Bluetooth, WWAN, and UWB.
- Fan state includes separate status and control access modes, command capabilities, cached desired/resume levels, quirks for non-standard EC addresses, second fan support, watchdog interval, and a delayed work item on `tpacpi_wq`.
- Battery state in `battery_info` stores per-battery start/stop threshold support/current values, available charge behaviours, and whether individual battery addressing is supported.

## Major Control Flow

### ACPI, Procfs, And Lifecycle Dispatch

Initialization code outside this chunk will call each `ibm_init_struct` entry. The visible subdriver init functions typically locate ACPI handles, probe method availability, apply DMI/BIOS/EC quirks through `tpacpi_check_quirks()`, set `tp_features`, and return `0` or `-ENODEV`.

ACPI notifications are installed per subdriver through `setup_acpi_notify()`. Runtime notifications enter `dispatch_acpi_notify()`, which ignores events unless `tpacpi_lifecycle == TPACPI_LIFE_RUNNING`, then calls the subdriver-specific notify function.

`/proc` operations are deliberately generic. `dispatch_proc_write()` copies at most one page from userspace, NUL-terminates it, calls the feature writer, and converts a zero return into the original byte count.

### Rfkill And Wireless Switch Flow

Bluetooth, WWAN, and UWB each provide firmware `get_status` and `set_status` callbacks. `tpacpi_new_rfkill()` allocates an rfkill device, reads the initial software state, queries WLSW through `hotkey_get_wlsw()`, initializes hardware-block state, registers the rfkill device, and stores it in `tpacpi_rfkill_switches[]`.

Writes from rfkill core or deprecated sysfs/procfs paths call the radio's `set_status()`, then immediately call `tpacpi_rfk_update_swstate()` to reflect what firmware actually accepted. WLSW is hardware-blocking and is updated globally by `tpacpi_rfk_check_hwblock_state()` or `tpacpi_send_radiosw_update()`.

### Hotkey And Input Flow

`hotkey_init()` detects the HKEY interface, HKEY version, firmware event masks, optional WLSW radio switch, tablet-mode method (`GMMS` or `MHKG`), camera shutter switch, and adaptive keyboard support. It sets up IBM or Lenovo sparse-keymap tables, reserves events that firmware/userspace should not duplicate by default, enables the HKEY interface with `MHKC`, programs event masks through `MHKM`, and installs input-device open/close callbacks.

Runtime ACPI notify event `0x80` drains `MHKP` until it returns zero. Events are grouped by high nibble:

- `0x1xxx`: hotkey keypresses and adaptive/extended key ranges.
- `0x2xxx`: wakeup reasons such as undock, bay eject, or critical battery.
- `0x3xxx`/`0x4xxx`: bay and dock acknowledgements/events.
- `0x5xxx`: human-interface state events such as tablet mode, lid, pen, brightness.
- `0x6xxx`: thermal alarms, AC changes, keyboard metadata, tablet changes, palm sensor events.
- `0x7xxx`: rfkill switch changes.
- `0x8xxx`: miscellaneous events including trackpoint doubletap.

Known events may generate evdev reports, sysfs notifications, rfkill state updates, thermal sensor dumps, or internal driver events. Unknown or intentionally forwarded events may generate ACPI netlink events for userspace.

When `CONFIG_THINKPAD_ACPI_HOTKEY_POLL` is enabled, NVRAM-backed events are polled by `hotkey_kthread()`. Configuration changes are coordinated with `hotkey_thread_data_mutex` and `hotkey_config_change`; userspace and driver masks decide which detected NVRAM deltas become input events.

### Lights, LEDs, CMOS, And Beep

Keyboard backlight uses HKEY `MLCG`/`MLCS`, registers `tpacpi::kbd_backlight`, and adds the keyboard-light hotkey to the driver mask. ThinkLight uses either CMOS commands or legacy `LGHT`, optionally reads status through `KBLT`, and registers `tpacpi::thinklight`.

The CMOS subdriver exposes raw CMOS command execution after validating command range `0..21`. The generic LED subdriver detects old/new ACPI or EC LED command modes, restricts unsafe LEDs unless configured otherwise, registers named LED class devices, and translates off/on/blink to legacy command encodings. Beep writes validate command range `0..17` and call `BEEP`, with a two-argument quirk for early models.

Mute and micmute LEDs are independent LED class devices named `platform::mute` and `platform::micmute` with default audio triggers. They call HKEY methods `SSMS` and `MMTS` and cache state for resume.

### Thermal And Brightness Flow

Thermal mode detection prefers EC thermal registers when EC model data exists. It handles standard 8/16-sensor EC layouts, non-standard 12-sensor EC layouts, ACPI `TMP0..TMP7`, and ACPI `UPDT`-refresh mode. HWMON attributes are conditionally visible based on selected mode; EC revision >= 3 also exposes CPU/GPU labels.

Brightness detection first evaluates ACPI video `_BCL` to infer brightness levels and to switch Lenovo Vista-era BIOSes into ACPI brightness mode. Native backlight registration is skipped if standard ACPI backlight is active unless module parameters force it. Supported native modes write either EC `HBRV` or repeated UCMS/CMOS step commands, with EC/NVRAM checkpointing on suspend, shutdown, and exit.

### Volume Flow

When ALSA support is enabled and the `alsa_enable` module parameter permits it, `volume_init()` decides whether EC volume+mute or mute-only is supported from quirks/module parameters. On Lenovo systems it first attempts software mute mode through `HAUM`/`SAUM`, which disables EC mute-button latching and unmutes the hardware gate. If software mute is unavailable or not requested, it registers a small ALSA card with read-only or read/write controls depending on `volume_control_allowed`.

EC writes are serialized by `volume_mutex` because EC register `0x30` and NVRAM mixer byte require read-modify-write. On suspend/shutdown/exit, EC state is checkpointed to NVRAM when using ECNVRAM mode and not in software mute mode.

### Fan Flow

`fan_init()` selects status and control access modes from ACPI method presence, EC probing, and quirks. Status can come from `GFAN`, `FANG`, standard EC registers, or non-standard EC registers. Control can use `SFAN`, `FANW`, `FANS`, or EC `HFSP`, but is disabled unless `fan_control_allowed` is set.

Fan reads report current status/level and tachometer speed. Writes can set level, auto, disengaged/full-speed, enable, disable, speed, or watchdog timeout if the detected command capabilities allow them. HWMON exposes `pwm1_enable`, `pwm1`, `fan1_input`, and optionally `fan2_input`; the driver exposes `fan_watchdog`.

The watchdog delayed work re-enables fan control if userspace leaves manual control active too long. Suspend caches the fan level, and resume only restores states that do not reduce cooling.

### Battery Flow

Battery support starts by defining HKEY battery methods for charge start/stop thresholds, force discharge, and inhibit charge. `tpacpi_battery_acpi_eval()` treats bit 31 of method results as a firmware error. `tpacpi_battery_probe()` checks method availability/support bits, detects individual battery addressing, fills per-battery threshold values and charge behaviour bits, and records `AUTO` as always available.

Visible sysfs helpers map power-supply device names to `BAT_PRIMARY`/`BAT_SECONDARY`, enforce start threshold `[0,99]`, stop threshold `[1,100]`, and start <= stop. Stop value `100` is translated to firmware value `0`. Charge behaviour writes parse the generic power-supply behaviour string and validate firmware state after toggling force-discharge or inhibit-charge.

## State Mutated In This Chunk

- Global lifecycle and handles: `tpacpi_lifecycle`, `root_handle`, `ec_handle`, feature ACPI handles, and the global subdriver list are read or prepared for later infrastructure.
- Global devices: `tpacpi_pdev`, `tpacpi_sensors_pdev`, `tpacpi_hwmon`, `tpacpi_pprof`, `tpacpi_inputdev`, and `tpacpi_inputdev_send_mutex` are referenced throughout this chunk.
- Feature flags: `tp_features` and `tp_warned` are updated by probing, warnings, and runtime control paths.
- Firmware identity: `thinkpad_id` is read by every quirk table in this chunk.
- Rfkill objects: `tpacpi_rfkill_switches[]` is populated/destroyed, and rfkill software/hardware block states are updated from firmware and WLSW.
- Hotkey masks/state: firmware/user/source/driver masks, wakeup reason, autosleep ack, adaptive keyboard saved mode, doubletap enable flag, optional poll thread and poll config are mutated.
- Input state: sparse keymap events and switch states for rfkill, tablet mode, and camera lens cover are reported under `tpacpi_inputdev_send_mutex`.
- LED/backlight/audio/fan class-device state: LED caches, keyboard backlight brightness, ThinkLight state, backlight device brightness, ALSA card/control private data, fan desired/resume levels, fan watchdog interval, and mute LED cached states are changed.
- EC/NVRAM state: many paths write EC registers, CMOS commands, or NVRAM mirror bytes for brightness, volume, and fan control.
- Battery state: `battery_info` records threshold support/current values, charge behaviour bitmasks, and individual-addressing support.

## Dependencies

This chunk depends on:

- Linux ACPI APIs: `acpi_evaluate_object()`, `acpi_get_handle()`, `acpi_get_devices()`, `acpi_install_notify_handler()`, ACPI battery/video helpers, and ACPI netlink event generation.
- EC/NVRAM APIs: `ec_read()`, `ec_write()`, `nvram_read_byte()`, and `nvram_write_byte()`.
- Kernel device frameworks: platform devices/drivers, sysfs attributes, procfs, hwmon, backlight, input/sparse-keymap, LED class, rfkill, power_supply battery hooks/charge behaviour helpers, ALSA control/card APIs, and PM callbacks.
- Synchronization/work primitives: mutexes, lockdep assertions, kthreads, freezer-aware thread stop, delayed work, workqueues, and lifecycle flags.
- Local/adjacent code outside this chunk: subdriver registration loops, platform-driver probe, attribute-group assembly, ThinkPad model probing, `tpacpi_driver_event()`, `palmsensor_refresh()`, later battery hook code, and later DYTC/proximity/profile/privacy-screen implementations.
- Build-time configuration: `CONFIG_THINKPAD_ACPI_DEBUG`, `CONFIG_THINKPAD_ACPI_DEBUGFACILITIES`, `CONFIG_THINKPAD_ACPI_HOTKEY_POLL`, `CONFIG_THINKPAD_ACPI_VIDEO`, `CONFIG_THINKPAD_ACPI_UNSAFE_LEDS`, and `CONFIG_THINKPAD_ACPI_ALSA_SUPPORT` materially change available code and ABI.

## Risks And Edge Cases

- `acpi_evalf()` returns boolean success rather than errno, so callers must consistently translate failures. It supports only integer inputs and integer/void outputs, and misuse of the compact format string is caught only at runtime.
- Many feature probes rely on firmware quirks and partial method availability. A method that exists but has side effects or broken return bits can cause a subdriver to register with unsafe assumptions.
- Deprecated procfs/sysfs compatibility paths still permit direct firmware/EC manipulation. Several writes are gated by `CAP_SYS_ADMIN`, module parameters, or feature flags, but legacy ABI behavior constrains stronger validation.
- Hotkey mask handling is subtle: firmware masks, NVRAM polling masks, userspace masks, and driver-required masks must stay synchronized. Incorrect changes can drop required events or duplicate brightness/volume events already handled by ACPI/input firmware.
- The optional hotkey poller depends on NVRAM edge detection and cannot reconstruct multiple keypresses between polls, especially for volume/mute and brightness.
- `hotkey_notify()` drains firmware events in a loop. Broken firmware that never returns zero could keep the notify path busy.
- Rfkill state has three sources: per-radio firmware state, WLSW hardware block, and rfkill core state. The code intentionally refreshes software state after writes, but racing WLSW changes can still make a userspace write appear ineffective.
- Video output switching is marked dangerous enough that even reads require `CAP_SYS_ADMIN`; old firmware methods may interact badly with graphics drivers.
- EC brightness and volume modes rely on model quirks. The code refuses unknown brightness firmware and Lenovo EC brightness writes, but forced module parameters can still expose fragile paths.
- Volume software mute changes EC mute-button mode and must be restored on exit. Failure to restore `SAUM` is only warned.
- Fan control is intentionally disabled by default. When enabled, wrong access-mode detection or unsupported EC semantics can affect thermal safety; the code adds safeguards such as minimum levels for auto/full-speed and resume never decreasing fan speed.
- Non-standard fan and thermal EC register support is quirk-driven. Missing quirks can hide sensors/fans; wrong quirks can read unrelated EC bytes.
- `mute_led_exit()` unregisters every mute LED class device and then calls `tpacpi_led_set()` for each index, even when init marked an LED unsupported. The cached negative state avoids firmware writes, but unregistering not-registered classdevs depends on init/exit sequencing outside this chunk.
- Battery threshold stores update cached stop threshold before the firmware set succeeds in the stop-threshold path. A failed firmware write returns an error but may leave `battery_info.batteries[battery].charge_stop` inconsistent until reprobe/readback.
- Battery charge-behaviour switching uses `min(ret, ...)` to combine results. This preserves negative errors but can obscure which of two firmware writes failed.

## Unresolved Cross-Chunk References

- The chunk boundary cuts the battery sysfs declarations after only `charge_control_start_threshold`. `charge_control_end_threshold`, `charge_behaviour`, compatibility attribute aliases, battery attribute groups, battery hook add/remove callbacks, battery quirks, and battery subdriver init/exit are outside this range.
- `tpacpi_driver_event()` is forward-declared and called by hotkey thermal/DYTC events, but its implementation is later in the file.
- `palmsensor_refresh()` is forward-declared and called from HKEY palm events; the proximity/DYTC sensor implementation is outside this chunk.
- The actual population of `thinkpad_id`, DMI probing, module parameters, `ibms_init[]`, `ibm_init()`, `ibm_exit()`, platform-driver probe, global attribute groups, module init/exit, and cleanup ordering are outside this chunk.
- Later subdrivers visible in the function index but outside the requested range include LCD PrivacyGuard, proximity sensors, DYTC platform profile, keyboard language, DPRC WWAN antenna type, auxmac, and HWDD.
- Attribute groups referenced by class/platform device registration are partly defined later; exact visibility and registration order must be confirmed in the final file report or adjacent chunk.


### chunk_7fd3da9d0641_0002 lines 9942-12275

# Chunk Research: chunk_7fd3da9d0641_0002

Source path: `sources/linux/drivers/platform/x86/lenovo/thinkpad_acpi.c`
Line range: 9942-12275

## Scope

This chunk is the final large section of `thinkpad_acpi.c`. It starts at the battery sysfs attribute declarations and ACPI battery hook registration, then covers several ThinkPad-specific feature blocks: Lenovo PrivacyGuard LCD shadow, palm/lap proximity sensors, DYTC platform profile, keyboard language, DPRC WWAN antenna type, auxiliary MAC pass-through, and hardware damage detection. It then defines driver and device attribute groups, platform drivers, HKEY event dispatch glue, generic subdriver init/exit infrastructure, ThinkPad/DMI probing, module parameters, module init/exit, and module metadata.

The range begins one line after `DEVICE_ATTR_RW(charge_control_start_threshold)` and therefore inherits battery show/store helpers and the first charge threshold attribute from the previous chunk. The range ends at `module_exit(thinkpad_acpi_module_exit)`, so there is no next in-file code after this chunk.

## APIs And Exported Surface

Battery support in this chunk exports power-supply sysfs attributes through `tpacpi_battery_groups`: `charge_control_end_threshold`, `charge_behaviour`, legacy aliases `charge_start_threshold` and `charge_stop_threshold`, and the inherited `charge_control_start_threshold`. `tpacpi_battery_add()` probes per-battery support and attaches these groups to ACPI battery power-supply devices through `battery_hook`; `tpacpi_battery_remove()` removes them. `tpacpi_battery_init()` clears global `battery_info`, applies a quirk table that forces primary-battery addressing on listed Lenovo models, and registers the hook.

The LCD shadow block registers a `drm_privacy_screen` device when HKEY methods `GSSS` and `SSSS` exist and the `GSSS` capability bit `0x10000` is set. Its `drm_privacy_screen_ops` surface is `lcdshadow_set_sw_state()` and `lcdshadow_get_hw_state()`. It also exposes a procfs subdriver named `lcdshadow` with `read` and `write` methods, where writes accept comma-separated numeric commands and set state `0` or `1`.

The proximity sensor block exposes two read-only sysfs attributes in `proxsensor_attr_group`: `dytc_lapmode` and `palmsensor`. It uses ACPI HKEY methods `DYTC` and `GPSS`, caches presence and state in `has_lapsensor`, `lap_state`, `has_palmsensor`, and `palm_state`, and hides unsupported attributes through `proxsensor_attr_is_visible()`.

The DYTC platform profile block registers Linux platform-profile support with `platform_profile_register()`. Its externally visible operations are `dytc_profile_probe()`, `dytc_profile_get()`, and `dytc_profile_set()` through `dytc_profile_ops`. Supported profile choices are low power, balanced, and performance. The module parameter `profile_force` can override capability selection with off, MMC, or PSC mode.

The keyboard language interface exposes a read/write `keyboard_lang` sysfs attribute when `tp_features.kbd_lang` is set. It maps string tokens such as `be`, `de`, `en`, `fr-ch`, and `jp` to firmware language codes and uses ACPI methods `GSKL` and `SSKL`.

The DPRC block exposes read-only `wwan_antenna_type` when the `DPRC` ACPI method reports type A or B. The auxmac block exposes a read-only string attribute named `auxmac` when a `\MACA` ACPI object returns a usable pass-through MAC string. The HWDD block exposes read-only `hwdd_status` and `hwdd_detail` attributes when hardware damage detection capability is present.

The infrastructure exports platform driver definitions for `tpacpi_pdriver` and `tpacpi_hwmon_pdriver`, driver-level attributes such as `debug_level`, `version`, and `interface_version`, module parameters for feature configuration, ACPI and DMI module aliases, author/version/license metadata, and the module entry points `thinkpad_acpi_module_init()` and `thinkpad_acpi_module_exit()`.

## Control Flow

Subdriver initialization is centralized in `ibms_init[]` and `ibm_init()`. `tpacpi_pdriver_probe()` allocates the input device, detects brightness capabilities, iterates over every `ibm_init_struct`, calls each optional init callback, applies any boot-time procfs command parameter through the subdriver `write` callback, and registers a devm cleanup action. `ibm_init()` treats positive returns and `-ENODEV` as "feature unavailable" rather than fatal, installs ACPI notify handlers when present, creates procfs entries when the subdriver has a `read` callback, and links successful subdrivers into `tpacpi_all_drivers`.

Module initialization starts in `thinkpad_acpi_module_init()`: it sets lifecycle state, reads DMI/firmware identity with `get_thinkpad_model_data()`, rejects unsupported machines with `probe_for_thinkpad()`, prints the banner, checks outdated firmware, initializes EC ACPI handles, creates a workqueue and proc directory, applies firmware bug quirks, registers the main platform device, probes the main platform driver, then creates the hwmon platform bundle. Every failure path calls `thinkpad_acpi_module_exit()` to unwind initialized global resources.

Module exit sets lifecycle state to exiting, unregisters the hwmon bundle, unregisters the main platform driver/device, removes the proc directory, destroys the workqueue, and frees DMI strings. Per-subdriver teardown is handled by `tpacpi_subdrivers_release()`, which iterates `tpacpi_all_drivers` in reverse order and calls `ibm_exit()` to remove ACPI notify handlers, proc entries, and subdriver-specific exit hooks.

HKEY event routing is handled by `tpacpi_driver_event()`. It converts selected firmware events into local subsystem refreshes: brightness and ALSA volume notifications, keyboard backlight hardware brightness changes, adaptive keyboard row changes, lap sensor and DYTC profile refreshes, PrivacyGuard state updates, AMT toggling, camera shutter switch reporting, trackpoint doubletap filter toggling, and platform profile cycling.

The DYTC profile path has several nested control paths. `tpacpi_dytc_profile_init()` queries DYTC version and function capabilities, detects MMC vs PSC mode, adjusts PSC profile encodings for DYTC version 9 or newer, registers a platform profile device, refreshes initial state, and forces balanced PSC mode as a workaround. `dytc_profile_set()` serializes changes with `dytc_mutex`, translates Linux profiles to firmware modes, issues MMC reset/set commands with CQL disable/reenable wrapping when needed, or issues PSC commands directly. `dytc_profile_refresh()` reads current firmware state, translates it back to a Linux profile, updates `dytc_current_profile`, and notifies the platform-profile core when the cached value changes.

## State And Data Model

This chunk stores feature presence, cached hardware state, and registered kernel objects in file-scope globals. Important state includes:

- Battery: `battery_info` inherited from the previous chunk, `tp_features.battery_force_primary`, and the registered `battery_hook`.
- LCD shadow: `lcdshadow_dev`, `lcdshadow_get_handle`, `lcdshadow_set_handle`, and `drm_privacy_screen` `hw_state`/`sw_state`.
- Sensors: `has_palmsensor`, `has_lapsensor`, `palm_state`, `lap_state`, and shared `dytc_version`.
- DYTC profiles: `dytc_current_profile`, `dytc_ignore_event`, `dytc_mutex`, `dytc_capabilities`, `dytc_mmc_get_available`, `dytc_amt_active`, `profile_force`, and PSC mode encoding variables.
- Keyboard/DPRC/auxmac/HWDD: `tp_features.kbd_lang`, `has_antennatype`, `wwan_antennatype`, `auxmac[]`, `hwdd_support_available`, and `ucdd_supported`.
- Driver lifetime: `proc_dir`, `force_load`, `tpacpi_pdev`, `tpacpi_sensors_pdev`, `tpacpi_hwmon`, `tpacpi_pprof`, `tpacpi_inputdev`, `tpacpi_wq`, `tpacpi_all_drivers`, and string fields in `thinkpad_id`.

Firmware state is accessed almost entirely through ACPI evaluation helpers. ACPI method names visible in this chunk include `GSSS`, `SSSS`, `DYTC`, `GPSS`, `GSKL`, `SSKL`, `DPRC`, `HWDD`, and absolute object `\MACA`. DMI state is read through `dmi_get_system_info()`, `dmi_find_device()`, `dmi_walk()`, and `dmi_first_match()`.

Synchronization is selective. LCD shadow operations require the DRM privacy-screen lock. DYTC profile set/refresh paths use `dytc_mutex`; CQL transition events are filtered with `dytc_ignore_event`. Keyboard backlight and camera shutter event updates use locks owned by their earlier chunks. Many simple presence/state flags are initialized during probe and then read locklessly by sysfs visibility or show methods.

## Dependencies

This chunk depends heavily on definitions from earlier in the same file: `struct ibm_struct`, `struct ibm_init_struct`, `tp_features`, `thinkpad_id`, `hkey_handle`, `ec_handle`, `tpacpi_*` global devices, ACPI helper `acpi_evalf()`, DMI quirk helpers, proc dispatch helpers, hotkey event constants, and all earlier subdriver data structures referenced in `ibms_init[]`.

Kernel subsystem dependencies include ACPI, DMI, platform devices/drivers, sysfs attribute groups, procfs, input, LED class, backlight, hwmon, power supply battery hooks, platform profile, DRM privacy screen, workqueues, mutexes, atomics, and module parameter infrastructure.

Several attribute groups in this chunk aggregate earlier groups: `adaptive_kbd_attr_group`, `hotkey_attr_group`, `bluetooth_attr_group`, `wan_attr_group`, `cmos_attr_group`, `thermal_attr_group`, `temp_label_attr_group`, `fan_attr_group`, and `fan_driver_attr_group` are declared before this range. `tpacpi_driver_event()` also calls earlier functionality such as `tpacpi_brightness_notify_change()`, `volume_alsa_notify_change()`, `kbdlight_sysfs_get()`, `adaptive_keyboard_change_row()`, `get_camera_shutter()`, and `platform_profile_cycle()`.

## Risks And Review Notes

- The chunk starts after one battery attribute declaration, so battery API documentation must merge with the previous chunk to avoid omitting `charge_control_start_threshold` and its show/store helpers.
- `tpacpi_battery_add()` returns `-ENODEV` if `device_add_groups()` fails, losing the original error code. That is a deliberate local simplification but makes diagnosis less precise.
- `lcdshadow_exit()` calls `drm_privacy_screen_unregister(lcdshadow_dev)` without a local null check. This relies on the DRM helper accepting null or on `exit` being called only after successful init. `lcdshadow_resume()` and `lcdshadow_read/write()` are more defensive.
- `lcdshadow_write()` calls `drm_privacy_screen_call_notifier_chain()` regardless of whether `lcdshadow_set_sw_state()` returned an error. A failed firmware set could still notify observers.
- `dytc_cql_command()` increments `dytc_ignore_event` before disabling CQL but does not decrement it on local command failure; the decrement is expected through a later thermal completion event in `tpacpi_driver_event()`. Error or event-loss behavior is a cross-path concern.
- `dytc_profile_set()` ignores the return value of `dytc_control_amt()` in the PSC path, so a profile set can report success even if AMT enable/disable failed.
- `convert_profile_to_dytc()` can return success without assigning `*perfmode` if `dytc_capabilities` has neither MMC nor PSC despite the profile being valid. Current init rejects that capability shape unless `profile_force` disables profiles, but the helper itself relies on external invariants.
- `hwdd_support_available` is set when `output & HWDD_NOT_SUPPORTED` is true, which is semantically surprising given the macro name. This may reflect firmware encoding, but it needs confirmation before changing.
- Sysfs show methods for cached DPRC and some sensor values do not refresh hardware state on every read. Updates depend on initialization or HKEY-triggered refresh paths.
- DMI string allocation in `get_thinkpad_model_data()` leaves cleanup to the caller on error, as stated in the function comment. The module init path does call `thinkpad_acpi_module_exit()`, but any future caller must preserve that contract.

## Unresolved Cross-Chunk References

- Previous chunk: battery threshold show/store helpers, `tpacpi_battery_store()`, `tpacpi_battery_show()`, `tpacpi_battery_probe()`, `tpacpi_battery_get_id()`, `battery_info`, and the missing line 9941 `DEVICE_ATTR_RW(charge_control_start_threshold)`.
- Previous chunks: all early subdriver implementations and data structures referenced by `ibms_init[]`, `tpacpi_groups[]`, `tpacpi_hwmon_groups[]`, and `tpacpi_driver_event()`.
- Previous chunks: ACPI event constants such as `TP_HKEY_EV_THM_CSM_COMPLETED`, `TP_HKEY_EV_PRIVACYGUARD_TOGGLE`, `TP_HKEY_EV_AMT_TOGGLE`, and `TP_HKEY_EV_PROFILE_TOGGLE`, plus the hotkey notify machinery that invokes `tpacpi_driver_event()`.
- Previous chunks: global lifecycle and device variables, ACPI handle initialization macros, firmware quirk tables such as `fwbug_list`, and helper macros like `TPID`, `TPID3`, `TPVER`, `TPACPI_ACPIHANDLE_INIT`, and `METHOD_ERR`.
- External kernel code: behavior of `battery_hook_register()`, `drm_privacy_screen_unregister()` on null pointers, `platform_profile_register/remove()`, `platform_profile_cycle()`, and ACPI firmware method semantics must be confirmed outside this file.

