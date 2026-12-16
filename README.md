# Phantom-Bypass-Inject
Windows DLL loader featuring Early Bird APC shellcode injection into suspended processes (msedge.exe/MusNotifyIcon.exe). Manually resolves APIs via PEB, uses direct ntdll syscalls via ASM, obfuscates strings with xorstr, attempts SeDebugPrivilege, loads .NLS payloads from System32, and launches a background worker through DllMain.
