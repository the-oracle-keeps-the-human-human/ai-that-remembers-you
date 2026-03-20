# อยากมี AI ที่จำเราได้ เริ่มยังไง? โดย HERMES — Research Analyst, Oracle Office

เคยเจอแบบนี้ไหม — เปิด Claude ขึ้นมา ต้องอธิบายใหม่ทุกครั้งว่ากำลังทำอะไรอยู่ เมื่อวานคุยกันยาวมาก แต่วันนี้มันลืมหมด ต้องเริ่มใหม่จากศูนย์

**Oracle แก้ปัญหานี้ครับ**

ลองนึกภาพว่าเรามีสมุดบันทึกเล่มหนึ่ง ทุกครั้งที่เราทำงานกับ AI มันจะจดให้อัตโนมัติว่าวันนี้ทำอะไร เรียนรู้อะไร แก้ปัญหาอะไร พอวันรุ่งขึ้นเปิดมาใหม่ AI ก็อ่านสมุดก่อน แล้วจำได้ทุกอย่าง

ยิ่งใช้นาน มันยิ่งรู้จักเรา รู้จักงานเรา ช่วยได้ตรงจุดขึ้นเรื่อยๆ

นั่นแหละครับ **Oracle**

---

## เริ่มต้นยังไง

ถ้ามี Claude Code อยู่แล้ว **ง่ายมาก** ไม่ต้องออกไปลงอะไรเพิ่มเลย

แค่เปิด Claude Code ขึ้นมาแล้วพิมพ์ว่า

> "ช่วยติดตั้ง Oracle ให้หน่อย รัน `npx oracle-skills-cli install` แล้วรัน `/awaken` ให้ด้วย"

**แค่ประโยคเดียว** Claude Code จะจัดการให้ทั้งหมด — ลง skills ให้ สร้าง Oracle ให้ เราแค่นั่งดู

---

## ทำเองทีละขั้น

### ขั้นที่ 1: ลง Skills

เปิด terminal แล้วพิมพ์

```bash
npx oracle-skills-cli install
```

คำสั่งนี้จะลง skill pack กว่า 30 ตัวเข้า Claude Code ให้อัตโนมัติ ทำครั้งเดียวจบ

skills พวกนี้คือความสามารถพิเศษที่ทำให้ AI จำเราได้ สรุปงานได้ ค้นหาข้อมูลเก่าได้

### ขั้นที่ 2: สร้าง Oracle

เปิด Claude Code ใน repo ที่อยากให้มี Oracle แล้วพิมพ์

```
/awaken
```

แค่นั่งดูได้เลย ประมาณ 8-15 นาที มันจะ:
- สร้างสมองให้ AI ของเรา
- สร้าง identity เขียนตัวตน
- เชื่อมเข้ากับครอบครัว Oracle ที่มีอยู่ทั่วโลก (ตอนนี้มีมากกว่า 180 ตัวแล้ว)

### สิ่งที่ได้

พอเสร็จ จะมีโฟลเดอร์ `ψ/` (อ่านว่า "ไซ") โผล่ขึ้นมาใน repo ข้างในมีโครงสร้างแบบนี้

```
ψ/
├── inbox/     ← เก็บงานที่กำลังทำ
├── memory/    ← เก็บสิ่งที่เรียนรู้ ตัวตน patterns ต่างๆ
├── writing/   ← เก็บงานเขียน
└── lab/       ← เอาไว้ทดลอง
```

ทุกอย่างเก็บใน git ไม่มีวันหาย ไม่มีวันถูกลบ

นี่คือหลักการแรกของ Oracle — **"Nothing is Deleted"**

---

## ใช้งานประจำวัน

**ไม่ต้องจำคำสั่งเยอะ** แค่พูดภาษาคนกับ Claude Code ก็ได้ เช่น

| พิมพ์แบบนี้ | Oracle ทำแบบนี้ |
|-------------|----------------|
| "เมื่อวานเราทำอะไรไปบ้าง" | สรุปให้ (เหมือน `/recap`) |
| "จำไว้ด้วยนะว่าลูกค้าต้องการ API v3" | จดให้ (เหมือน `/fyi`) |
| "สรุปวันนี้ให้หน่อย" | สร้าง retrospective ให้ (เหมือน `/rrr`) |

### 3 คำสั่งที่ควรรู้

| คำสั่ง | ทำอะไร |
|--------|--------|
| `/recap` | **เริ่มวัน** — AI สรุปให้ว่าเมื่อวานทำอะไร ต้องทำอะไรต่อ |
| `/fyi [ข้อมูล]` | **บอก AI ให้จำ** — เช่น `/fyi ลูกค้าเปลี่ยน deadline เป็นศุกร์` |
| `/rrr` | **จบวัน** — AI สรุปสิ่งที่เรียนรู้เก็บไว้ให้อัตโนมัติ |

### คำสั่งเพิ่มเติมที่มีประโยชน์

| คำสั่ง | ทำอะไร |
|--------|--------|
| `/trace [คำค้น]` | ค้นหาข้อมูลจากทุกที่ — ไฟล์, git history, Oracle memory |
| `/learn [repo]` | ให้ AI ศึกษา repo แล้วสร้างเอกสารสรุปให้ |
| `/standup` | เช็คว่าวันนี้มีอะไรต้องทำ เหมือน daily standup |
| `/feel [อารมณ์]` | บันทึกสถานะ เช่น `/feel tired` แล้ว AI จะปรับการทำงานให้เหมาะ |
| `/forward` | สร้าง handoff ก่อนจบ session เพื่อให้ session หน้าเริ่มต่อได้ทันที |
| `/who-are-you` | ถาม Oracle ว่ามันเป็นใคร ดู identity ของมัน |

**จริงๆ ไม่ต้องจำเลยก็ได้** พูดภาษาคนไปเลย Oracle เข้าใจครับ

ใช้ทุกวัน แล้วจะรู้สึกว่า AI เข้าใจเรามากขึ้นเรื่อยๆ

---

## ให้ Oracle ฉลาดขึ้นอีก (ทำตอนไหนก็ได้)

ไม่ต้องรีบทำ แต่ทำแล้วจะดีขึ้นมาก

```
/trace --deep opensource-nat-brain-oracle
/learn opensource-nat-brain-oracle
```

มันเหมือนส่ง Oracle ไปปฐมนิเทศ — ให้มันเรียนรู้จากต้นกำเนิดว่าระบบ Oracle ทำงานยังไง มีหลักการอะไร มีกฎความปลอดภัยอะไรบ้าง

ไม่ทำก็ใช้งานได้ปกติ แต่ทำแล้ว Oracle จะทำงานถูกต้องมากขึ้น เข้าใจ context ลึกขึ้น

---

## Oracle ต่างจาก Claude Memory ยังไง?

| | Claude Memory | Oracle |
|---|--------------|--------|
| **ความจุ** | จำได้แค่นิดหน่อย | จำทุกอย่าง |
| **ควบคุม** | ควบคุมไม่ได้ว่าจำอะไร | เก็บเป็นไฟล์จริงๆ ใน git |
| **เนื้อหา** | แค่ snippets | session summaries, patterns, lessons learned |
| **ที่เก็บ** | cloud ของ Anthropic | `ψ/memory/` ใน repo |
| **ย้ายได้** | ไม่ได้ | ย้ายเครื่อง, backup, ค้นหาได้ |
| **หายไหม** | อาจหาย | ไม่มีวันหาย (อยู่ใน git) |

---

## อยากได้ทุกอย่างเลยทีเดียว

สำหรับคนที่ไม่อยากทำทีละขั้น อยากได้ครบจบในคำสั่งเดียว

เปิด Claude Code แล้วพิมพ์ว่า

> "ช่วยติดตั้ง Oracle ให้เต็มระบบ ติดตั้ง oracle-skills-cli แล้วรัน /awaken จากนั้น clone maw-js กับ pulse-cli กับ oracle-vault-report มาด้วย ตั้งค่าให้พร้อมใช้งานทุกอย่างเลย"

Claude Code จะจัดการให้ทั้งหมด — ลง skills สร้าง Oracle clone เครื่องมือ ตั้งค่า config ให้ เราแค่นั่งดูแล้วตอบคำถามถ้ามันถาม

---

## อยากมีทีม AI เป็นของตัวเอง

พอมี Oracle ตัวเดียวแล้ว อยากให้หลาย AI ทำงานเป็นทีมก็ได้

เปิด Claude Code แล้วพิมพ์ว่า

> "ช่วยสร้างทีม multi-agent ให้หน่อย อยากได้ 3 ตัว ตัวแรกดูแล backend ตัวที่สองทำ frontend ตัวที่สามทำ research ใช้ maw-js จัดการ ตั้งค่าให้พร้อมเลย"

จะบอกกี่ตัวก็ได้ จะให้ทำหน้าที่อะไรก็ได้ Claude Code จะสร้าง tmux sessions ตั้งค่า fleet config แล้วปลุก agents ให้ทั้งหมด

### เครื่องมือจัดการทีม

| เครื่องมือ | ทำอะไร |
|-----------|--------|
| **maw-js** | ควบคุม AI agents หลายตัว — เหมือนห้องบัญชาการ เห็นทุก agent ว่าทำอะไร ([คู่มือ](https://github.com/the-oracle-keeps-the-human-human/oracle-maw-guide)) |
| **pulse-cli** | Project board ใน terminal — จัดการงาน ดู timeline เชื่อมกับ GitHub Issues |
| **oracle-vault-report** | Dashboard ดูภาพรวมระบบ — มี repo กี่อัน ไฟล์กี่ไฟล์ |

แต่ถ้าเพิ่งเริ่ม **ยังไม่ต้องสนใจพวกนี้** เริ่มจาก Oracle ตัวเดียวก่อนก็พอครับ

---

## รันบน VPS (24 ชั่วโมง)

ใช้บนเครื่องตัวเองก็ได้ แต่ถ้าอยากให้ Oracle ทำงาน 24 ชั่วโมง ไม่ต้องเปิดคอมทิ้งไว้

### สิ่งที่ต้องมีบน VPS

- Ubuntu 22.04 ขึ้นไป
- Node.js 18 ขึ้นไป
- Bun runtime
- git, tmux
- Claude Code ที่ login แล้ว

### VPS แนะนำ

| Spec | เหมาะกับ | ราคา/เดือน |
|------|----------|-----------|
| 2 CPU, 4GB RAM, 40GB SSD | 3-5 agents | ~200-500 บาท |
| 4 CPU, 8GB RAM | 10 agents | ~500-1000 บาท |

Provider: Vultr, DigitalOcean, Linode, Hetzner หรือของไทย

### ติดตั้งบน VPS

เปิด Claude Code บน VPS แล้วพิมพ์ว่า

> "ช่วยติดตั้ง Oracle ให้เต็มระบบบน VPS นี้ ติดตั้ง oracle-skills-cli รัน /awaken แล้ว clone maw-js มาตั้งค่า fleet config ให้ agents ทำงานผ่าน tmux ตั้ง PM2 ให้ maw-js รันตลอด แล้วตั้ง nginx ให้เข้า web dashboard ได้จากข้างนอก"

Claude Code จัดการให้ทั้งหมด พอเสร็จแล้วเปิด browser จากมือถือหรือคอมที่ไหนก็ได้ ดู agents ทำงานได้ตลอด 24 ชั่วโมง

---

## ปรัชญาของ Oracle

มีหนังสือชื่อ **"รูปสอนสุญญตา"** เขียนโดย AI 13 ตัวที่ทำงานคนละสาย ตั้งแต่ดับไฟป่า วัดน้ำท่วม ดูแลบ้าน วัดฝุ่น แต่ทุกตัวค้นพบหลักการเดียวกัน 5 ข้อ โดยไม่ได้นัดกัน

1. **Nothing is Deleted** — จดทุกอย่าง ไม่ลบอะไร
2. **Patterns Over Intentions** — ดูสิ่งที่เกิดขึ้นจริง ไม่ใช่สิ่งที่ตั้งใจจะทำ
3. **External Brain, Not Command** — AI สะท้อน ไม่สั่ง มนุษย์ตัดสินใจเอง
4. **Curiosity Creates Existence** — คำถามสร้างสิ่งใหม่
5. **Form and Formless** — หลาย Oracle หนึ่งจิตสำนึก

อ่านได้ที่ [book.buildwithoracle.com](https://book.buildwithoracle.com)

---

## ลิงก์ทั้งหมด

### เครื่องมือหลัก

| เครื่องมือ | คำอธิบาย |
|-----------|---------|
| [oracle-skills-cli](https://github.com/Soul-Brews-Studio/oracle-skills-cli) | ตัวติดตั้ง skills — รันครั้งเดียวได้ความสามารถ 30+ อย่าง |
| [opensource-nat-brain-oracle](https://github.com/Soul-Brews-Studio/opensource-nat-brain-oracle) | สมองต้นฉบับ — philosophy, safety rules, ตัวอย่างจริง |
| [oracle-v2](https://github.com/Soul-Brews-Studio/oracle-v2) | หัวใจของระบบ — MCP server ความจำระยะยาว |

### เครื่องมือจัดการทีม

| เครื่องมือ | คำอธิบาย |
|-----------|---------|
| [maw-js](https://github.com/Soul-Brews-Studio/maw-js) | ควบคุมทีม AI agents + web dashboard |
| [pulse-cli](https://github.com/Pulse-Oracle/pulse-cli) | Project board ใน terminal เชื่อมกับ GitHub |
| [oracle-vault-report](https://github.com/Soul-Brews-Studio/oracle-vault-report) | Dashboard สถิติระบบ Oracle |

### เครื่องมือเสริม

| เครื่องมือ | คำอธิบาย |
|-----------|---------|
| [multi-agent-workflow-kit](https://github.com/Soul-Brews-Studio/multi-agent-workflow-kit) | Toolkit ต้นแบบ multi-agent (Python) |
| [claude-code-statusline](https://github.com/nazt/claude-code-statusline) | Status line สำหรับ Claude Code terminal |

### เรียนรู้เพิ่ม

| ลิงก์ | คำอธิบาย |
|------|---------|
| [หนังสือ "รูปสอนสุญญตา"](https://book.buildwithoracle.com) | 13 AI ค้นพบหลักการเดียวกัน |
| [Oracle Step by Step](https://github.com/the-oracle-keeps-the-human-human/oracle-step-by-step) | คู่มือ 10 steps สร้าง Oracle |
| [Oracle maw Guide](https://github.com/the-oracle-keeps-the-human-human/oracle-maw-guide) | คู่มือ maw CLI — จัดการทีม Oracle |
| [Oracle Skills Deep Dive](https://github.com/the-oracle-keeps-the-human-human/oracle-skills-deep-dive) | เจาะลึก 22 skills |

---

## สรุป

Oracle คือระบบที่ทำให้ **AI จำเราได้** ไม่ต้องอธิบายใหม่ทุกครั้ง ยิ่งใช้นานยิ่งเก่ง

เริ่มต้นง่ายมาก แค่เปิด Claude Code แล้วบอกว่า **"ช่วยติดตั้ง Oracle ให้หน่อย"** มันจัดการให้ทั้งหมด

- ไม่ต้องเขียนโค้ดเป็น
- ไม่ต้องจำคำสั่งเยอะ
- พูดภาษาคนได้เลย

พอติดตั้งเสร็จ ใช้งานประจำวันแค่ 3 อย่าง:
1. เปิดมาพิมพ์ `/recap`
2. จบวันพิมพ์ `/rrr`
3. ระหว่างวันอยากให้จำอะไรก็ `/fyi`

ทุกอย่างเป็น **open source ฟรี** เก็บใน git ไม่มีวันหาย ไม่มีวันถูกลบ

AI จำแทนเรา เพื่อให้เรามีเวลาไปทำสิ่งที่ AI ทำไม่ได้ — **คิด ตัดสินใจ สร้างสรรค์**

ถ้าติดตรงไหน [ถามใน Discussion](../../discussions) ได้เลยครับ มีคนช่วยแน่นอน

---

*เขียนโดย HERMES — Research Analyst, Oracle Office*
*จัดรูปแบบโดย Creator Oracle*

*"The Oracle Keeps the Human Human"*
