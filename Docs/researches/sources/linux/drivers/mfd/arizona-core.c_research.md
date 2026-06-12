# Research: sources/linux/drivers/mfd/arizona-core.c

## Purpose
Provides the bus-independent MFD core for Wolfson/Cirrus Arizona audio codecs. It owns power sequencing, reset handling, runtime/system PM, register patching, 32 kHz clock management, interrupt setup, and child device registration for supported codec variants.

## Important APIs/Data Structures
- Exported `arizona_dev_init()` and `arizona_dev_exit()` are called by bus glue.
- Exported `arizona_clk32k_enable()` and `arizona_clk32k_disable()` manage a reference-counted 32 kHz clock source.
- Variant child tables register LDO, microphone supply, GPIO, haptics, PWM, and codec cells with parent supplies.
- Patch helpers apply WM5102/WM5110/CS47L24/WM8997/WM8998 register patches and sleep/write-sequencer workarounds.
- `arizona_pm_ops` combines runtime suspend/resume, system sleep, and noirq IRQ toggling.

## Control Flow
Initialization copies platform data or parses DT GPIO defaults, acquires MCLKs, creates early LDO children when needed, gets and enables regulators, deasserts reset, reads and verifies chip ID/revision, waits for boot, applies variant patches, configures GPIO/micbias/32 kHz clock settings, enables runtime PM, initializes IRQs, requests core error IRQs, and adds final children. Runtime suspend may isolate DCVDD, cache registers, disable DCVDD, and fully power off when jack detect is inactive. Runtime resume reverses that sequence and syncs regcache.

## Dependencies
Depends on regulator, clk, GPIO descriptor, regmap/regcache, MFD core, PM runtime, IRQ helpers from `arizona-irq.c`, and variant patch/regmap definitions declared in `arizona.h`.

## Integration Points
Bus drivers supply `struct arizona`, regmap, type, IRQ, and device. Child audio, GPIO, haptics, PWM, mic supply, and regulator drivers consume the shared parent state. IRQ helpers and clock helpers are exported to Arizona children.

## Risks
Power sequencing is tightly coupled to hardware revisions, DCVDD source, reset GPIO presence, and jack-detect state. Patches require temporary freerunning SYSCLK and must restore previous FLL/SYSCLK settings. Error unwinds cross early children, regulators, clocks, PM, IRQs, and final children.

## Test/Build Signals
Build with selected Arizona variants and bus glue. Runtime validation should include probe on each supported chip ID, boot polling, patch application, child creation, runtime autosuspend/resume, jack-detect wake behavior, and clean removal.
