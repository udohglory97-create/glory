import React from "react"; import { motion } from "framer-motion"; import { Button } from "@/components/ui/button"; import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"; import { Input } from "@/components/ui/input"; import { Textarea } from "@/components/ui/textarea"; import { Badge } from "@/components/ui/badge"; import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar"; import { Separator } from "@/components/ui/separator"; import { Mail, Instagram, Facebook, Youtube, Quote, CheckCircle2, ExternalLink, Sparkles, HeartHandshake, CalendarClock, TrendingUp, Palette, PlaySquare, CalendarDays, Layers, Users } from "lucide-react";

const fadeUp = { hidden: { opacity: 0, y: 20 }, show: { opacity: 1, y: 0, transition: { duration: 0.6 } }, };

const Section = ({ id, title, subtitle, children }) => (

  <section id={id} className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
    <motion.div initial="hidden" whileInView="show" viewport={{ once: true, amount: 0.2 }} variants={fadeUp}>
      <div className="flex items-end justify-between gap-4 mb-8">
        <div>
          <h2 className="text-3xl sm:text-4xl font-bold tracking-tight">{title}</h2>
          {subtitle && <p className="text-muted-foreground mt-2 max-w-2xl">{subtitle}</p>}
        </div>
      </div>
      {children}
    </motion.div>
  </section>
);export default function PortfolioSite() { return ( <div className="min-h-screen bg-gradient-to-b from-white to-slate-50 text-slate-900"> {/* Top bar */} <header className="sticky top-0 z-50 backdrop-blur bg-white/70 border-b"> <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between"> <a href="#home" className="flex items-center gap-2 font-semibold text-lg"> <Sparkles className="w-5 h-5" /> Glory Udoh </a> <nav className="hidden md:flex items-center gap-6 text-sm"> {[ ["About", "about"], ["Expertise", "expertise"], ["Services", "services"], ["Portfolio", "work"], ["Results", "results"], ["Testimonials", "testimonials"], ["Contact", "contact"], ].map(([label, id]) => ( <a key={id} href={#${id}} className="hover:opacity-80"> {label} </a> ))} </nav> <div className="flex items-center gap-2"> <Button asChild className="rounded-2xl"> <a href="#contact">Let’s Work</a> </Button> </div> </div> </header>

{/* Hero */}
  <section id="home" className="relative overflow-hidden">
    <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <div className="grid md:grid-cols-2 items-center gap-10">
        <motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.7 }}>
          <Badge className="mb-4 rounded-2xl">Social Media Manager · Coach · Creative Designer</Badge>
          <h1 className="text-4xl sm:text-5xl font-extrabold leading-tight">
            Showcasing expertise across <span className="text-slate-500">strategy, design, and coaching</span>
          </h1>
          <p className="mt-4 text-lg text-slate-600 max-w-xl">
            I help individuals and brands grow by offering social media management, coaching, visual design, video editing, content planning, and more.
          </p>
          <div className="mt-6 flex flex-wrap gap-3">
            <Button asChild className="rounded-2xl">
              <a href="#contact">Work With Me</a>
            </Button>
            <Button asChild variant="outline" className="rounded-2xl">
              <a href="#expertise">See My Skills</a>
            </Button>
          </div>
          <div className="mt-6 flex items-center gap-3 text-sm text-slate-600">
            <CheckCircle2 className="w-4 h-4" /> Content creation · Coaching · Graphic Design · Strategy
          </div>
        </motion.div>
      </div>
    </div>
  </section>

  {/* About */}
  <Section id="about" title="About Glory" subtitle="Social Media Manager, Coach, and Creative Professional">
    <div className="space-y-4 max-w-3xl">
      <p>
        I combine creativity, strategy, and teaching to help brands and individuals shine online. With experience in social media management, coaching, design, and scheduling, I provide a 360° approach to digital presence.
      </p>
    </div>
  </Section>

  {/* Expertise */}
  <Section id="expertise" title="My Expertise" subtitle="Here’s what I bring to the table.">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        { icon: <Users className="w-6 h-6" />, title: "Coaching", desc: "Helping individuals and teams learn social media skills and strategies." },
        { icon: <CalendarClock className="w-6 h-6" />, title: "Social Media Management", desc: "From planning to posting, I manage complete online presence." },
        { icon: <Palette className="w-6 h-6" />, title: "Graphic Design", desc: "Creating eye-catching visuals with Canva and creative design tools." },
        { icon: <PlaySquare className="w-6 h-6" />, title: "Visual Editing", desc: "Editing and enhancing visuals and short-form videos for impact." },
        { icon: <CalendarDays className="w-6 h-6" />, title: "Content Calendars", desc: "Building structured content calendars for consistency and growth." },
        { icon: <Layers className="w-6 h-6" />, title: "Scheduling & Tools", desc: "Using schedulers to ensure timely and effective content publishing." },
      ].map((e) => (
        <Card key={e.title} className="rounded-3xl">
          <CardHeader>
            <div className="flex items-center gap-2 text-slate-600">{e.icon}<span className="uppercase text-xs tracking-wider">Expertise</span></div>
            <CardTitle className="text-xl">{e.title}</CardTitle>
          </CardHeader>
          <CardContent className="text-sm text-slate-600">{e.desc}</CardContent>
        </Card>
      ))}
    </div>
  </Section>

  {/* Services */}
  <Section id="services" title="Services" subtitle="How I can support your goals.">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        {
          title: "Coaching Programs",
          desc: "One-on-one and group sessions to empower you to manage your digital presence.",
          bullets: ["Social media basics", "Advanced growth tactics", "Practical workshops"],
          icon: <Users className="w-5 h-5" />,
        },
        {
          title: "Creative Design & Editing",
          desc: "Professional graphics, reels, and visuals tailored to your brand.",
          bullets: ["Brand visuals", "Video reels", "Custom templates"],
          icon: <Palette className="w-5 h-5" />,
        },
        {
          title: "Strategy & Scheduling",
          desc: "Content calendars, posting schedules, and analytics insights.",
          bullets: ["Content calendar setup", "Scheduling", "Performance reporting"],
          icon: <CalendarDays className="w-5 h-5" />,
        },
      ].map((s) => (
        <Card key={s.title} className="rounded-3xl">
          <CardHeader>
            <div className="flex items-center gap-2 text-slate-600">{s.icon}<span className="uppercase text-xs tracking-wider">Service</span></div>
            <CardTitle className="text-xl">{s.title}</CardTitle>
          </CardHeader>
          <CardContent className="space-y-2 text-sm">
            <p>{s.desc}</p>
            <ul className="list-disc pl-5 space-y-1">
              {s.bullets.map((b) => (
                <li key={b}>{b}</li>
              ))}
            </ul>
          </CardContent>
        </Card>
      ))}
    </div>
  </Section>

  {/* Portfolio */}
  {/* Portfolio */}
  <Section id="work" title="Portfolio" subtitle="Some projects I’ve contributed to — past clients and current collaborations.">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        { title: "Ketvert Marketing Agency", note: "Full-page management: daily posts, story funnels, and campaign support." },
        { title: "Escostore", note: "Product showcases and gift-campaign creatives and product highlight reels." },
        { title: "IJM", note: "Awareness posts, community engagement, and event promos." },
      ].map((p) => (
        <Card key={p.title} className="rounded-3xl hover:shadow-lg transition-shadow">
          <CardHeader>
            <CardTitle className="text-lg flex items-center justify-between">
              {p.title}
              <a href="#" className="text-sm font-normal inline-flex items-center gap-1 hover:underline">
                View <ExternalLink className="w-4 h-4" />
              </a>
            </CardTitle>
          </CardHeader>
          <CardContent className="text-sm text-slate-600">{p.note}</CardContent>
        </Card>
      ))}
    </div>

    <div className="mt-8">
      <h3 className="text-lg font-semibold mb-3">Current collaborations</h3>
      <div className="grid md:grid-cols-3 gap-6">
        {[
          { title: "Trendng", note: "Short-form videos, trend-led content, and rapid testing." },
          { title: "Become Version", note: "Coaching creatives, funnels, and course promo assets." },
          { title: "Diddeet", note: "Motivation series, explainer reels, and community engagement." },
        ].map((p) => (
          <Card key={p.title} className="rounded-3xl hover:shadow-lg transition-shadow">
            <CardHeader>
              <CardTitle className="text-lg flex items-center justify-between">
                {p.title}
                <a href="#" className="text-sm font-normal inline-flex items-center gap-1 hover:underline">
                  View <ExternalLink className="w-4 h-4" />
                </a>
              </CardTitle>
            </CardHeader>
            <CardContent className="text-sm text-slate-600">{p.note}</CardContent>
          </Card>
        ))}
      </div>
    </div>
  </Section>

  {/* Results */}
  <Section id="results" title="Results" subtitle="Impact of my work — example snapshots (replace with your real numbers).">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        { kpi: "+4,100", label: "Followers gained (90 days)" },
        { kpi: "+68%", label: "Engagement rate increase" },
        { kpi: "2.1x", label: "Average reach growth" },
      ].map((r) => (
        <Card key={r.label} className="rounded-3xl">
          <CardContent className="p-6">
            <div className="flex items-center gap-3">
              <TrendingUp className="w-5 h-5" />
              <div>
                <p className="text-3xl font-bold leading-tight">{r.kpi}</p>
                <p className="text-sm text-slate-600">{r.label}</p>
              </div>
            </div>
          </CardContent>
        </Card>
      ))}
    </div>
    <p className="text-xs text-slate-500 mt-3">These are example metrics. Replace with actual case-study numbers, dates and platform names.</p>
  </Section>

  {/* Testimonials */}
  <Section id="testimonials" title="Testimonials" subtitle="What clients and partners say about working with me.">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        {
          name: "Agency Lead",
          role: "Ketvert Marketing Agency",
          quote: "Glory is consistent and thoughtful. She keeps our page active and on‑brand.",
        },
        {
          name: "Project Owner",
          role: "Daily Christian Inspiration",
          quote: "Captions are clear and uplifting. Our engagement keeps improving.",
        },
        {
          name: "Parent / Client",
          role: "Emmy Music Academy",
          quote: "Communication is timely and warm. Events are always well promoted.",
        },
      ].map((t, i) => (
        <Card key={i} className="rounded-3xl">
          <CardContent className="p-6">
            <Quote className="w-6 h-6 mb-3" />
            <p className="text-slate-700">“{t.quote}”</p>
            <div className="mt-4 flex items-center gap-3">
              <Avatar className="h-10 w-10"><AvatarImage src="" /><AvatarFallback>{t.name[0]}</AvatarFallback></Avatar>
              <div>
                <p className="font-medium">{t.name}</p>
                <p className="text-sm text-slate-500">{t.role}</p>
              </div>
            </div>
          </CardContent>
        </Card>
      ))}
    </div>
  </Section>

  {/* Contact */}
  <Section id="contact" title="Contact Me" subtitle="Tell me about your project — or book a quick call.">
    <Card className="rounded-3xl">
      <CardContent className="p-6">
        <form className="grid md:grid-cols-2 gap-4">
          <div className="space-y-2">
            <label className="text-sm">Name</label>
            <Input placeholder="Your full name" />
          </div>
          <div className="space-y-2">
            <label className="text-sm">Email</label>
            <Input type="email" placeholder="you@example.com" />
          </div>
          <div className="md:col-span-2 space-y-2">
            <label className="text-sm">Project</label>
            <Textarea rows={5} placeholder="What do you need?" />
          </div>
          <div className="md:col-span-2 flex items-center justify-between gap-3">
            <div className="flex items-center gap-3 text-sm text-slate-600">
              <Mail className="w-4 h-4" /> glory@email.com
            </div>
            <div className="flex gap-2">
              <Button className="rounded-2xl" type="button">Send</Button>
              <Button asChild variant="outline" className="rounded-2xl">
                <a href="#">Book a free 15‑min call</a>
              </Button>
            </div>
          </div>
        </form>
      </CardContent>
    </Card>
  </Section>

<footer className="py-10">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex flex-col sm:flex-row items-center justify-between gap-4">
            <p className="text-sm text-slate-600">© {new Date().getFullYear()} Glory Udoh. All rights reserved.</p>
            <div className="flex items-center gap-4">
              <a href="https://instagram.com/ketvertagency" className="inline-flex items-center gap-1 text-sm hover:underline"><Instagram className="w-4 h-4" /> Instagram</a>
              <a href="https://facebook.com" className="inline-flex items-center gap-1 text-sm hover:underline"><Facebook className="w-4 h-4" /> Facebook</a>
              <a href="https://youtube.com" className="inline-flex items-center gap-1 text-sm hover:underline"><Youtube className="w-4 h-4" /> YouTube</a>
            </div>
          </div>
        </div>
      </footer>
    </div>
  );
}
