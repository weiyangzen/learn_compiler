# Research: sources/linux/drivers/macintosh/windfarm_pm72.c

## Purpose
`windfarm_pm72.c` implements thermal control for AGP PowerMac G5 `PowerMac7,2` and `PowerMac7,3`. It coordinates CPU front/rear fans, optional liquid-cooling pumps, backside/U3 fan, drive-bay fan, slots fan, and cpufreq clamp.

## Important APIs/Data Structures
The driver stores per-chip CPU temperature/voltage/current sensors, CPU fan/pump controls, auxiliary sensors/controls, `cpu_mpu_data[]`, `cpu_pid[]`, `backside_pid`, and `drives_pid`. Key routines are `cpu_setup_pid()`, `cpu_fans_tick_split()`, `cpu_fans_tick_combined()`, `backside_setup_pid()`, `drives_setup_pid()`, `pm72_tick()`, and notifier binding functions.

## Control Flow
Init machine-gates on PowerMac7,2/7,3, counts CPU nodes, loads MPU data, requests provider modules when modular, and registers as a Windfarm platform client. Notifier events bind named controls and sensors. The first tick initializes CPU PID from MPU EEPROM, backside PID according to U3 revision, drive-bay PID, and fixes slots fan PWM. Later ticks clear transient failure bits, run split or combined CPU logic depending on pump detection, then run backside and drive-bay loops.

## Dependencies
The file depends on Windfarm core, PID helpers, MPU calibration, OF CPU and U3 nodes, SMU headers, platform driver infrastructure, reboot/poweroff, and provider modules such as FCU, LM75, AD7417, MAX6690, and cpufreq clamp.

## Integration Points
It expects sensor names like `cpu-diode-temp-0`, `cpu-voltage-0`, `cpu-current-0`, `backside-temp`, and `hd-temp`, and control names from FCU/SMU fan providers. `cpufreq-clamp` is used during any failure.

## Risks
The subset contains duplicated macro/value lines and repeated assignments/returns, which should be treated as possible merge artifacts. High CPU overtemperature triggers `machine_power_off()` directly. If MPU data is missing, the module refuses to load; if sensors fail later, fans and clamp are forced high.

## Test/Build Signals
Build tests need the Windfarm, MPU, and provider symbol set. Runtime signals include detected chip count, successful MPU parsing, CPU loop start log, pump detection switching to combined algorithm, and fan max/clamp behavior under sensor errors or forced overtemperature.
